---
title: "Patching Runtimes at Scale on VKS"
date: 2026-12-17T22:49:38.000Z
draft: false
summary: "patching the runtime under every app on VKS with one commit"
tags: ["kubernetes", "vmware", "vks", "vcf", "argocd", "cloud-native"]
---

<!-- TODO: Figures still to make: img-1 (CF pattern, the platform swaps the layer under the apps), img-2 (PR #8 with the green verify check), img-3 (PR #12 failed verify), img-4 (Argo CD UI, four apps synced on the new digest), img-5 (PR #11 automerge disabled). Scale comparison table for 'What it costs at scale' still to build (static HTML, 10 / 100 / 1,000 apps). Before publishing: confirm PHP2Shell CVE-2026-109618/109619 and CVE-2026-126714 IDs and fixed versions on php.net and NVD; push github.com/warroyo/runtime-patching-lab public; rewrite its README for PHP. -->

With the amount of CVEs that are coming out these days, patching apps on Kubernetes quicker has become more important, particularly at scale where you might have many applications across many clusters and many application teams. This pattern for patching has been done by Cloud Foundry for many years, where the actual runtime is handled by the platform team, and the application teams do not need to care about the actual patching of their runtime. The platform handles all of it, and instead of going through and patching a number of applications throughout a number of application teams, they simply patch the runtime, and this is much quicker. So how can we handle this on Kubernetes? That's what we're going to tackle in this blog.

## A pattern we know works

I mentioned this in the intro, but to add a little more. With Cloud Foundry, there's the concept of [stemcells](https://bosh.io/docs/stemcell/) and [stacks](https://docs.cloudfoundry.org/devguide/deploy-apps/stacks.html). The stemcells hold the OS for the VMs the platform runs on, and the stack (`cflinuxfs4`) is the root filesystem every app container runs on. By patching those, you can simply roll them out across your platform, and all the apps on top will end up running on a patched OS without the app teams doing anything.

Then there's the second piece, the actual application runtime. This is handled through [buildpacks](https://docs.cloudfoundry.org/buildpacks/). The app says which line of the runtime it wants, like PHP 8.5, and the buildpack ships the latest patch for that line, so you can restage an application with a new buildpack without changing any of the application code, and it will be patched. A patch release keeps the ABI the same, so compiled extensions keep working too. This can all be managed by the platform team without having to go to the application teams.

So, for example, patching the recent PHP vulnerability, PHP2Shell, for many teams running Cloud Foundry was simply taking in the new patch from the buildpack ([php-buildpack v5.1.4](https://github.com/cloudfoundry/php-buildpack/releases/tag/v5.1.4) added PHP 8.5.12, 8.4.27, 8.3.36 and 8.2.35) and restaging their applications with `cf restage --strategy rolling`, so there's no downtime. No application teams to bother, no pipelines to have to rerun or anything like that. Very simple for the platform team to manage.

![](img-1.png)

## On Kubernetes, every app owns its runtime

If we look at the way this is done in Kubernetes, typically you'll have a Dockerfile, and at the top of that Dockerfile there will be a `FROM` line with the base image that's going to be used. The runtime dependencies and the application are then built on top of that base image. This is codified in the Dockerfile, and that's typically how the images are created for each application. So if we need to patch many applications, not only do we have to get an updated base image, we also then have to go through and run build pipelines for every application so that they pull down the latest and build on top of it, and then we have to roll that out into our actual Kubernetes cluster. So if we have 1,000 applications, that would mean we have 1,000 build pipelines that would run, as well as 1,000 deployment pipelines. And this could potentially be managed by multiple dev teams.

On top of that, every one of those 1,000 images gets scanned and reports the same CVE until its rebuild lands, so the security team is chasing 1,000 findings instead of one. And since each team rebuilds on its own schedule, the fleet isn't patched until the slowest team ships.

## Split the runtime from the app

Recently, Kubernetes added a feature called [image volumes](https://kubernetes.io/docs/concepts/storage/volumes/#image). Image volumes let a Pod mount the contents of an OCI image as a read-only volume, so those files no longer have to be baked into the container image. That means a Kubernetes manifest can have, in this case, a runtime image as the container and the app as an image volume mounted into it ([here's how to use one](https://kubernetes.io/docs/tasks/configure-pod-container/image-volumes/)). What this allows us to do is split the application from the underlying runtime, which follows a similar pattern to what we've done with Cloud Foundry. It's not exactly the same, but it starts to bring in some of the same benefits.

For the rest of this post, let's use the recent PHP vulnerability, PHP2Shell ([CVE-2026-109618](https://nvd.nist.gov/vuln/detail/CVE-2026-109618) and [CVE-2026-109619](https://nvd.nist.gov/vuln/detail/CVE-2026-109619)), as an example. It's a remote code execution bug in PHP 7.3 through 8.5, so every PHP app needs a patched runtime. In my lab, I have a few PHP apps running on PHP 8.5.11, which is vulnerable, and we'll walk through getting all of them patched without rebuilding a single one.

### The runtime is the container image

If we look at the code below, we'll see that the image is set to a `platform-runtime` placeholder and that we're mapping a volume in for the application. The app never names its runtime. Instead, the platform fills in that placeholder, and the rest of this post walks through how. It's a combination of TrueSource, [Renovate](https://docs.renovatebot.com/), [Argo CD](https://argo-cd.readthedocs.io/) and [vSphere Kubernetes Service(VKS)](https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-service-administration-and-development/9-0/managing-vsphere-kubernetes-service.html) that replaces `platform-runtime` with the real runtime image dynamically, so we can roll out a patch without having to change the application. The runtime image itself comes from [TrueSource Trusted Artifacts](https://techdocs.broadcom.com/us/en/truesource-software/platform/truesource-trusted-artifacts/commercial/trusted-artifacts/index.html), which gives us a known, trusted source to pull it from, so that we know we're getting the patches and we have the provenance for where they came from.

```yaml
      containers:
        - name: app
          image: platform-runtime   # placeholder, replaced by the platform
          command: ["php", "-d", "extension=/app/ext/igbinary.so", "-S", "0.0.0.0:8080", "-t", "/app"]
          volumeMounts:
            - name: app
              mountPath: /app
      volumes:
        - name: app
          image:
            reference: native-ext-app
```

### The app is a FROM scratch image volume

If we look at the actual Dockerfile for the application, we'll see that it's not pulling in any runtime. It's built `FROM scratch`. So this image is only going to contain the actual application and anything it needs alongside it, like its dependencies or compiled libraries.

```dockerfile
# App volume: no OS, no interpreter. The image root is mounted at the
# volume's mountPath (/app), so files go at /.
FROM scratch
COPY index.php /index.php
```

The image volume feature is a native Kubernetes feature. The command below will show you how to check if it's actually turned on. In VKS, it's on by default in Kubernetes 1.37.

```sh
kubectl get --raw /metrics | grep -E 'kubernetes_feature_enabled\{name="(ImageVolume|ImageVolumeWithDigest|MutatingAdmissionPolicy)"'
```

## The pipeline in one picture

If we look at the diagram below, we'll see the two different patching paths and how each one rolls out to the environment. We have the runtime patching path as well as the application patching path. Let's focus on the runtime path, because that's what we're talking about in this post. What's happening here is we have TrueSource Trusted Artifacts as our source, and a new patch gets published. Renovate is watching for that, and it's going to find the new upstream patch and rewrite it into our runtime pointer, a small config file that maps each runtime line to an image. That change comes in as one PR, and it only merges once the image's signature is verified. Argo CD then uses the runtime pointer to replace the runtime placeholder in each application's Kubernetes manifest with the new runtime, and rolls out that new version. Notice we didn't change anything on the application side. All that's happening here is effectively one commit with a new runtime, which Argo CD rolls out to all of our applications, and they all pick up the new patch.

{{< bundle-asset "diagram.css" >}}

<figure class="rpd" role="group" aria-label="Two paths into the cluster. A runtime patch: TrueSource publishes it, Renovate opens one signed pull request to the runtime pointer, and Argo CD sets it on every app. An app change: CI builds one app volume and changes one app. Every Pod runs the shared runtime image with its own app volume at /app.">
  <div class="rpd-paths">
    <div class="rpd-lane rpd-platform">
      <p class="rpd-label">Platform</p>
      <p class="rpd-sub">a runtime patch</p>
      <div class="rpd-node"><b>TrueSource</b><span>signed runtime images</span></div>
      <div class="rpd-arrow"><i>new patch</i></div>
      <div class="rpd-node"><b>Renovate</b><span>one PR, signature verified</span></div>
      <div class="rpd-arrow"><i>merge</i></div>
      <div class="rpd-node rpd-key"><b>Runtime pointer</b><code>line: image@digest</code></div>
      <div class="rpd-arrow rpd-tall"><i>one commit</i></div>
    </div>
    <div class="rpd-lane rpd-app">
      <p class="rpd-label">App team</p>
      <p class="rpd-sub">a code or dependency change</p>
      <div class="rpd-node"><b>App repo</b><span>code + dependencies</span></div>
      <div class="rpd-arrow"><i>push</i></div>
      <div class="rpd-node"><b>CI</b><span>builds one app volume</span></div>
      <div class="rpd-arrow"><i>new digest</i></div>
      <div class="rpd-node rpd-key"><b>App manifest</b><code>line + volume digest</code></div>
      <div class="rpd-arrow rpd-tall"><i>one app</i></div>
    </div>
  </div>
  <div class="rpd-argo">
    <b>Argo CD</b><span>ApplicationSet</span><span class="rpd-sep"></span>
    <em>sets each app's runtime from its line, then syncs</em>
    <span class="rpd-narrow">reads the runtime pointer and every app manifest</span>
  </div>
  <div class="rpd-arrow rpd-tall"></div>
  <div class="rpd-cluster">
    <p class="rpd-label">VKS cluster</p>
    <div class="rpd-pods">
      <div class="rpd-pod"><b>Pod · app-a</b>
        <div class="rpd-layer rpd-rt">runtime image<small>shared</small></div>
        <div class="rpd-layer rpd-vol">app volume<small>/app</small></div></div>
      <div class="rpd-pod"><b>Pod · app-b</b>
        <div class="rpd-layer rpd-rt">runtime image<small>shared</small></div>
        <div class="rpd-layer rpd-vol">app volume<small>/app</small></div></div>
      <div class="rpd-pod"><b>Pod · app-n</b>
        <div class="rpd-layer rpd-rt">runtime image<small>shared</small></div>
        <div class="rpd-layer rpd-vol">app volume<small>/app</small></div></div>
    </div>
  </div>
  <div class="rpd-take">
    <div><span class="rpd-dot rpd-sig"></span><span><b>Runtime CVE:</b> 1 PR, 0 app builds, every app patched</span></div>
    <div><span class="rpd-dot rpd-ink"></span><span><b>App change:</b> 1 build, 1 app, the runtime untouched</span></div>
  </div>
</figure>

## Following one CVE through the platform path

Okay, let's dive a bit into the details of what's actually happening here.

### A patched runtime ships

As we mentioned, a new patched runtime ships upstream in TrueSource. So we need to take that new runtime image and push it out to our applications.

### Renovate opens one PR to the pointer

Let's start by looking at the actual config. This config file, a ConfigMap, is the runtime pointer. This is where we associate each runtime line, like `php-8.5`, with the actual image and its digest, and it's what Renovate is going to update.

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: platform-runtimes
  namespace: platform-runtimes
data:
  php-8.5: <harbor>/<proxy-project>/containers/photon-5/php-fpm:8.5.13-photon-5-r9@sha256:366a5f5972007e075ac58b4d494a69d5a4c832826fe5ca0894077a5cb93e539c
```

Renovate doesn't know about our runtime pointer out of the box, so we give it a [custom regex manager](https://docs.renovatebot.com/modules/manager/regex/). If we look at the regex here, Renovate is going to look at our pipeline files, in this case the runtime pointer, and pull four things out of each line. Those are the runtime line name (`php-8.5`), the image, the current tag and the current digest. It then goes and looks up on Broadcom the different tags available for that TrueSource image. We write the result back to a Harbor-based path, because Harbor is our internal registry. We're not pulling directly from TrueSource. We're proxy caching through Harbor. The catch is that a proxy cache only knows about tags someone has already pulled, so Renovate has to look the tags up upstream (`packageNameTemplate` swaps the Harbor path for Broadcom's) and then write the Harbor path back into the file.

The `versioningTemplate` is how Renovate makes sense of a TrueSource tag like `8.5.13-photon-5-r9`. It splits it into the PHP version (`8.5.13`), the OS (`photon-5`) and a build number (`r9`). That way it can tell a patch (`8.5.11` to `8.5.13`) from a minor (`8.5` to `8.6`), and a rebuild of the same version (`r4` to `r9`) still counts as an update.

```json
{
  "customType": "regex",
  "managerFilePatterns": [
    "/^pipeline/platform/runtimes\\.yaml$/"
  ],
  "matchStrings": [
    "\\s(?<line>[a-z]+-\\d+\\.\\d+): (?<depName>[^\\s@]+/photon-5/[a-z-]+):(?<currentValue>[^\\s@:]+)@(?<currentDigest>sha256:[a-f0-9]{64})"
  ],
  "datasourceTemplate": "docker",
  "versioningTemplate": "regex:^(?<major>\\d+)\\.(?<minor>\\d+)\\.(?<patch>\\d+)-(?<compatibility>photon-5)-r(?<build>\\d+)$",
  "depTypeTemplate": "runtime-line",
  "packageNameTemplate": "{{{replace '<harbor>/<proxy-project>/' '<tanzu-hub-registry>/' depName}}}"
}
```

Once it finds a newer patch, it's going to modify the runtime pointer. The rules below decide what happens next. We ignore any minors here, because those aren't compatible. A new minor can change the runtime's ABI, so anything compiled against `8.5` may not load on `8.6`. A new minor becomes a new runtime line that apps move to on their own, which we'll come back to later. `separateMinorPatch` is important because without it Renovate only offers the newest version, which is a minor, and the patch never shows up. We also need the last two Composer rules, so Renovate doesn't update the PHP version in the application itself.

```json
{ "matchDepTypes": ["runtime-line"], "separateMinorPatch": true },
{ "matchDepTypes": ["runtime-line"], "matchUpdateTypes": ["minor", "major"], "enabled": false },
{ "matchDepTypes": ["runtime-line"], "matchUpdateTypes": ["patch", "digest"],
  "groupName": "runtime patches", "automerge": true, "automergeType": "pr" },
{ "matchManagers": ["composer"], "automerge": false },
{ "matchManagers": ["composer"], "matchDepNames": ["php"], "enabled": false }
```

Here's what the PR looks like. It's one line with a new tag and a new digest, still on the Harbor path.

```diff
 data:
-  php-8.5: <harbor>/<proxy-project>/containers/photon-5/php-fpm:8.5.11-photon-5-r4@sha256:8304b57fe068b1d24f7b799cbaa6ba640d65de30d75f564d622516acbd12c092
+  php-8.5: <harbor>/<proxy-project>/containers/photon-5/php-fpm:8.5.13-photon-5-r9@sha256:366a5f5972007e075ac58b4d494a69d5a4c832826fe5ca0894077a5cb93e539c
```

![](img-2.png)

#### Aside: automerge only after cosign verify, once per fleet

With security in mind, we obviously want to verify the signature on our upstream runtime images. This next section of code runs as a check on the PR and validates the signature, and the provenance, against Broadcom's published key before anything merges.

```yaml
      - name: Verify signature and provenance of every runtime line
        run: |
          set -euo pipefail
          yq '.data | to_entries | .[] | .key + " " + .value' pipeline/platform/runtimes.yaml |
          while read -r line image; do
            image=${image/<harbor>\/<proxy-project>\//<tanzu-hub-registry>/}
            name=${image%@*}
            ref="${name%:*}@${image#*@}"
            echo "::group::$line ($ref)"
            cosign verify --key .github/cosign/truesource.pub --insecure-ignore-tlog "$ref" > /dev/null
            cosign verify-attestation --key .github/cosign/truesource.pub --insecure-ignore-tlog \
              --type slsaprovenance1 "$ref" > /dev/null
            echo "::endgroup::"
            echo "$line: signed, SLSA provenance verified"
          done
```

If the cosign signature doesn't match, this PR will not merge, and you'll get an actual error like this one.

```
Error: no signatures found
error during command execution: no signatures found
##[error]Process completed with exit code 10.
```

It's also worth noting that this is one single PR that gets rolled out to everything. We didn't have to make multiple PRs into multiple repos, and the signature only gets checked once.

![](img-3.png)

### The ApplicationSet injects the pointer into every app

We want app teams to know which runtime to pick, and we don't want the platform team going in and updating every single manifest file, which would go against the whole point of platform patching. So each app has an `app.yaml` that defines which runtime the app uses. It names a runtime line, like `php-8.5`, which is an abstraction, rather than the full image and digest. The app team still pins its own app volume by digest in its kustomization, and CI updates that digest for them.

When the app is deployed, an Argo CD [ApplicationSet](https://argo-cd.readthedocs.io/en/stable/operator-manual/applicationset/) reads the runtime line from each app's `app.yaml` and looks that line up in the runtime pointer. It then sets the real runtime image in place of the `platform-runtime` placeholder using [kustomize images](https://argo-cd.readthedocs.io/en/stable/user-guide/kustomize/). That happens in the Argo CD Application that the ApplicationSet generates, so nothing in the app's manifest files changes. When the pointer changes, every Application on that line gets the new image.

```yaml
# Read by the ApplicationSet. The app team picks a runtime line;
# the platform decides which image that line means.
app:
  runtime: php-8.5
```

```yaml
# The app team pins its own app volume (CI updates this digest).
# The runtime image (platform-runtime) is set by the platform's ApplicationSet.
images:
  - name: native-ext-app
    newName: ghcr.io/warroyo/runtime-patching-lab/native-ext-app
    digest: sha256:d8cfe68332dc32cd605848ccb5933fba2e557172fd01357ba17eb6e327ec739b
```

```yaml
  generators:
    - matrix:
        generators:
          - git:
              repoURL: https://github.com/warroyo/runtime-patching-lab.git
              revision: main
              files:
                - path: pipeline/apps/*/app.yaml
              requeueAfterSeconds: 30
          - git:
              repoURL: https://github.com/warroyo/runtime-patching-lab.git
              revision: main
              files:
                - path: pipeline/platform/runtimes.yaml
              pathParamPrefix: runtimes
              requeueAfterSeconds: 30
  template:
    metadata:
      name: '{{ .path.basename }}'
      labels:
        runtime-line: '{{ .app.runtime }}'
    spec:
      source:
        kustomize:
          images:
            - 'platform-runtime={{ index .data .app.runtime }}'
      destination:
        name: demo-cluster   # the cluster Secret's name
        namespace: demo-ns
```

### Pods restart on the new runtime; the apps are untouched

Once the checks pass, like validating the image signature, and the PR merges, the new runtime rolls out to the running applications. In this case there's no application rebuild, no app images rebuilt, and no application pipeline that has to rerun. It's simply the single merge, deployed by Argo CD out to all of the applications. And because we're changing the runtime image in each Deployment, every app goes through a normal Kubernetes rolling update.

In my lab, all 8 Pods were Ready on PHP 8.5.13 within 59 seconds of the merge. The igbinary extension in `native-ext-app`, which was built against 8.5.11, loaded on 8.5.13 without a rebuild, because a patch release keeps the same ABI. Here's what the apps report after the rollout.

```
hello on PHP 8.5.13
native-ext-app on PHP 8.5.13: igbinary 3.2.17RC1 (/app/ext/igbinary.so, round trip ok), guzzlehttp/psr7 3.6.2
```

![](img-4.png)

## What keeps it safe

Because we need to keep ABI compatibility, and because we want to make sure app teams aren't picking runtimes that aren't available or validated by the platform team, we need some guardrails. There are three, keeping apps on platform runtimes, failing safely when a runtime is bad, and rolling back easily.

### Apps can't pick their own runtime

The first guardrail is a [ValidatingAdmissionPolicy](https://kubernetes.io/docs/reference/access-authn-authz/validating-admission-policy/) in each cluster. It checks that every app Deployment names a runtime line, that the line exists in the runtime pointer, and that the app container runs the platform's image for that line, pinned by digest. If an app team tries to bring its own image, a tag without a digest, or a line the platform doesn't offer, the Deployment is rejected. Here are the denials from my lab.

```yaml
  variables:
    - name: line
      expression: >-
        has(object.metadata.labels) && 'runtime.example.com/line' in object.metadata.labels
        ? object.metadata.labels['runtime.example.com/line'] : ''
    - name: platformRepo
      expression: >-
        variables.line in params.data
        ? params.data[variables.line].split('@')[0].substring(0, params.data[variables.line].split('@')[0].lastIndexOf(':'))
        : ''
    - name: apps
      expression: object.spec.template.spec.containers.filter(c, c.name == 'app')
  validations:
    - expression: variables.line != ''
      message: "Deployments here must set the label runtime.example.com/line"
    - expression: variables.platformRepo != ''
      messageExpression: "'unknown runtime line: ' + variables.line"
    - expression: variables.apps.all(c, c.image.contains('@sha256:'))
      messageExpression: "'container app must be digest-pinned by the platform (line ' + variables.line + ')'"
    - expression: >-
        variables.apps.all(c, c.image.split('@')[0].substring(0, c.image.split('@')[0].lastIndexOf(':')) == variables.platformRepo)
      messageExpression: "'container app must run the platform runtime for ' + variables.line + ' (' + variables.platformRepo + ')'"
```

```
own image (docker hub): container app must be digest-pinned by the platform (line php-8.5)
tag not digest: container app must be digest-pinned by the platform (line php-8.5)
unknown line: unknown runtime line: php-8.4
platform image: deployment.apps/hello-a configured (server dry run)
```

### A bad runtime stalls; old Pods keep serving

The policy checks where the runtime comes from, not whether it works with every app. If a bad runtime makes it into the pointer, Kubernetes is the next guardrail. In my lab I put a PHP 8.4 image under the `php-8.5` line on purpose. The plain PHP apps ran fine on it, but `native-ext-app`'s igbinary extension was built for 8.5 and refused to load, so its new Pod never got Ready. The rollout stopped at its progress deadline, and because the Deployment doesn't take old Pods down until new ones are Ready, the old Pods kept serving the whole time.

```
PHP Warning:  PHP Startup: igbinary: Unable to initialize module
Module compiled with module API=20250925
PHP    compiled with module API=20240924
These options need to match
```


### Rollback is git revert

If a runtime rolls out and fails for some other reason, rolling back is just changing the runtime back. Since the pointer lives in git, that's a `git revert` of the pointer commit, and Argo CD rolls every app back to the previous runtime. In my lab the Pods were Ready on the old runtime about 5 minutes after the push, most of that being Argo CD polling git. Renovate will offer the same patch again afterwards, but it won't automerge a patch that was already automerged once, so a person has to decide to try it again.

```sh
git revert --no-edit $(git log --format=%H -1 --grep='v8.5.13-photon-5-r9')
git push origin main
```

```
🚦 **Automerge**: Disabled because a matching PR was automerged previously.
```

![](img-5.png)

### Seeing the fleet

One valuable piece here is that because every app runs a platform runtime image, we can now look across the environment and see what everything is running on. This is useful when security asks what's vulnerable in the environment, or what's been patched. In this case, we could use a script like the one below, which groups every running app by its runtime line and digest and shows whether that line is current with the runtime pointer. You could also use something like Prometheus with [kube-state-metrics](https://github.com/kubernetes/kube-state-metrics) to surface the same details across your entire fleet.

```
$ pipeline/scripts/fleet.sh demo-ns
php-8.5  sha256:366a5f597200  current  pods=8  apps=hello-a,hello-b,hello-c,native-ext-app
```

```promql
count by (image_spec) (kube_pod_container_info{namespace="demo-ns", container="app"})
```

## The app team's path

Now that we've covered how the platform team rolls out a new runtime, let's take a look at what the app team is responsible for. The app team simply packages its code and dependencies, and chooses a runtime line. When there's a CVE in one of the app's dependencies, it's just a normal app change. That also makes the app team responsible for making sure the runtime line it picks is actually compatible with its code and dependencies. For example, the igbinary extension in `native-ext-app` is compiled code, so it has to be built against the same runtime line it runs on, PHP 8.5 in this case. It doesn't need the exact patch, which is why it kept working from 8.5.11 to 8.5.13. In my lab, CI builds the app volume against the runtime image for the app's line, so the two stay matched. If it does get messed up, it isn't a huge deal to fix, because as we saw in the previous section, a broken rollout stalls with the old Pods still serving, and rolling back is easy.

### A new runtime minor is a new line

To keep ABI compatibility and make sure we're not regularly breaking apps, a new runtime minor is always a new line in the runtime pointer, never a patch to an existing one. That means when a fix needs a new minor because there's no patch release for the one an app is on, switching is the app team's responsibility. The platform team adds the new line to the pointer, and the app team changes the line in its `app.yaml`. PHP2Shell is a good example. There's no fix for PHP 8.1, so an app on 8.1 has to move to a line that has one, like 8.2.

## What it costs at scale

So what does this look like at scale? When every app defines its own runtime, every single application image needs its own PR, approval, build and scan for each runtime CVE. With hundreds or thousands of apps, that easily adds up to many hours of pipeline runs before the rollouts even start. With the pointer-based model we've gone through in this post, it's just one PR, which is a lot faster. You still have to roll out every application, since each one restarts on the new runtime, but you don't have to run a pipeline build for each of them. At the rate CVEs are coming out now, with frontier AI models finding more of them, this saves a ton of time and gets you patched much faster.

| Per runtime CVE, N apps | App owns its runtime | Platform runtime pointer |
|---|---|---|
| PRs | N | 1 |
| Approvals | N | 0 (automerge after the signature check) |
| App builds | N | 0 |
| Scans reporting the CVE | N | 1 (the runtime image) |
| Pod restarts | N | N |

## Final thoughts and takeaways

I think this is a really good model for mature platform teams that have good processes for how they handle golden images and the developer pipelines that deliver applications. However, there are some gotchas. What used to be a single immutable image is now two immutable images, the runtime and the app, and they have to work together. Each one is still pinned and versioned, but the combination is decided at deploy time. A runtime patch can put an app on a runtime it was never built or tested with, so compatibility between the two becomes something the platform and app teams have to manage.

A few things come with that. Apps with compiled code, like the igbinary extension in my lab, break if they land on the wrong runtime minor. The app's dependencies have to be scanned separately from the runtime. And a runtime patch reaches every app before any one of them has been tested on it. So the trade-off is really patching speed for security versus validating each app on its new runtime before it ships. To make that safe, you want a firm contract that patches stay within a runtime line, rollouts that go out in waves with good health checks, and a fast rollback, and you can add tests that run your apps against a new runtime before the pointer moves.

In this post, we used a handful of off-the-shelf components. TrueSource provides the runtime images, and Renovate works through the patching. Argo CD and ApplicationSets, with kustomize, roll those images out to the apps. A ValidatingAdmissionPolicy, which is a built-in Kubernetes feature, makes sure the right runtime is being rolled out. And image volumes, which are part of upstream Kubernetes and available on VKS, let us split the app from the runtime. All of this is off the shelf, really no custom code here. Everything from my lab is in the [runtime-patching-lab](https://github.com/warroyo/runtime-patching-lab) repo if you want to try it yourself.
