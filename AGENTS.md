# Reviewing the Knative documentation website

Review documentation as an end-to-end reader journey, not just Markdown,
grammar, valid links, or working commands. Improve user outcomes with the
smallest coherent change. Do not manufacture stylistic objections after the
reader's problem is solved.

## Audience and scope

- Assume baseline Kubernetes knowledge: pods, containers, images, Deployments,
  Services, contexts, namespaces, and ordinary administration need no primer.
- Assume readers can install binaries on PATH. Explain Knative-specific
  concepts, behavior, task prerequisites, and non-obvious workflow boundaries.
- Assume a working container engine. Delegate Docker installation and daemon,
  socket, context, and host-runtime troubleshooting to vendor documentation.
  Knative build, run, publish, registry, and image-verification steps remain in
  scope. Do not add Docker Hub account tutorials.
- Documentation is versioned. Put test-version provenance in review reports,
  not "tested with version X" prose in published pages. Keep real compatibility
  requirements and explicit versions needed to perform an installation.
- Stay within the requested change and its direct handoffs. Do not turn a
  bounded recheck into an audit of the entire advanced documentation corpus.

## Review through three lenses

### Reader journey

Follow the actual navigation as the relevant reader:

- An application developer learning Knative.
- An experienced developer completing a specific container, function, or event
  task.
- A platform administrator installing, configuring, upgrading, or removing
  Knative.

Give each task page a clear primary reader role. Avoid interleaving
application-developer steps with platform-administrator setup. When a task depends
on another role, state what that role must provide and link to its procedure
rather than making the reader follow both workflows.

For each important page, identify the starting state, promise, required actions,
observable success, and next action. Can the reader explain what to do without
knowing the author's intended design? Do linked prerequisites and continuation
pages actually supply what the preceding page promises?

### Information architecture

Evaluate the change as it will fit into `main`, not as an isolated addition.

- Does it belong in Get Started, Functions, Serving, Eventing, or Install and
  Manage? Inspect the current navigation rather than assuming an older layout.
- Is the title accurate about component, method, audience, and outcome? A
  Serving-only recipe must not promise a complete Serving-and-Eventing install.
- Give each substantial task one canonical home. Reference pages should link
  to complete procedures rather than accumulating competing installation guides.
- Put substantial alternative workflows on dedicated pages when embedding them
  would interrupt the ordinary sequence. Link to alternatives before readers
  encounter incompatible commands, and explain where the alternative ends.
- Make important routes discoverable from the sidebar and relevant entry pages.
  A working deep link is not sufficient evidence of findability.
- Prefer shallow task/topic groups, concise labels, and scannable H2-based TOCs.
  Avoid single-item wrappers, repetitive prefixes, catch-all groups, thin stubs,
  and unnecessary page sprawl. Collapse fragmented lessons when doing so improves
  the task flow; do not merge genuinely distinct tasks just to reduce page count.
- Keep landing pages concise. Do not reflexively add prerequisite badges,
  repeated component names, setup reminders, or preambles. Put prerequisites
  where work starts.
- Preserve existing URLs and useful anchors when moving published content, using
  the repository's redirect or relocation conventions.

### Diátaxis and instructional coherence

Use Diátaxis to diagnose reader problems, not to impose category names on the
navigation. Consult https://diataxis.fr/ when a framework judgment needs support.

- Tutorials guide learning toward a concrete outcome with a controlled main path.
- How-to guides complete a real task from a stated starting state.
- Explanation develops understanding; reference provides reliable lookup facts.
- Brief explanations, shared prerequisite guides, necessary platform branches,
  and clearly marked optional extensions are not inherently harmful mixing.
- Keep optional work distinct from the main path. Readers must know whether to
  skip it, whether it changes prerequisites, and where to resume.
- Distinguish harmful duplication from helpful repetition. Repeated safety checks
  or settings serving different resources may be necessary; competing recipes
  with unclear ownership are not.

## Review workflow

1. **Establish the baseline.** Check the PR head, target branch, current worktree
   state, changed files, navigation, and neighboring pages. Preserve unrelated
   work. Compare against current `main` and the relevant published release.
2. **Experience the website.** Start with rendered pages, navigation, TOCs, tabs,
   disclosures, and direct handoffs. Use browser text/DOM checks and a few targeted
   screenshots when layout matters. Inspect Markdown and templates to substantiate
   findings afterward. If only source or rendered HTML was inspected, say so;
   do not claim a browser walkthrough.
3. **Trace content ownership.** When material moves or disappears, record whether
   useful content was retained, relocated, replaced, or lost. The original site
   is a comparison baseline, not an infallible source of truth.
4. **Walk the procedure.** Check prerequisites, execution environment, working
   directory, filenames, namespaces, placeholders, version compatibility,
   registry credentials/trust, and retained configuration. Identify where each
   command runs and which artifacts must cross an environment boundary.
5. **Follow the exit.** Inspect linked DNS, networking, authentication, deployment,
   verification, and cleanup instructions. A correct core procedure can still
   lead to an unsupported API, public download, unmirrored image, lost settings,
   or an inappropriate direct edit of an Operator-managed resource.
6. **Check publication.** Inspect the actual version/build mechanism. A PR preview
   at `/docs/` does not prove merging to `main` updates stable `/docs/`. Determine
   whether a release-branch backport is needed, and report it separately.
7. **Validate proportionately.** Use the repository's documented build command;
   currently `./hack/mkdocs.sh build --strict` builds this checkout. Check changed
   shell/YAML examples and rendered links/anchors. Runtime tests require explicit
   authorization and are separate from content review.
8. **Recheck outcomes.** Revisit changed routes and their direct handoffs after
   edits. Confirm the original problem is gone and no regression was introduced;
   do not approve merely because the requested wording appeared.

## Command and configuration checks

- Check API versions against the chosen release's CRDs, not the product release
  number or another resource's API version.
- With the Operator, configure managed settings through the custom resource.
  Direct ConfigMap changes may be overwritten.
- Clearly distinguish complete resources from fragments to merge into existing
  files. Preserve registry overrides, ingress choices, queue-proxy settings, and
  other task-critical configuration when adding a later setting.
- Make repeated or error-prone work executable where practical. An inventory of
  twelve images plus one example export is weaker than a complete mapping and
  export loop. Test mappings and failure cases without creating a bespoke harness.
- Verification must state what success looks like, not merely print resources.
  Check the resources that matter to the task, including non-obvious generated
  Jobs, caches, and injected containers.
- Explain what cleanup removes and what persists. Keep commands scoped to the
  reader's resources and namespace.

## Safety and evidence

Review is read-only unless editing or execution is explicitly requested. Do not
install host tools, inspect credentials, change kubeconfig, create/delete clusters
or containers, publish images, or execute destructive cleanup just to review prose.

When runtime testing is authorized, use a dedicated environment and explicit
kubeconfig. Do not touch an existing cluster accidentally. Track resources you
create and report what remains; remove them when requested. Commit and push only
when authorized, to the intended branch, without overwriting unrelated work.

Keep these claims distinct:

- Observed rendered-content/navigation behavior.
- Static or shell/YAML validation.
- Inferred or untested command behavior.
- Actual runtime installation/application behavior.

Record adaptations made during testing. A custom helper that fills a missing
instruction proves the implementation can work, not that the published recipe
is complete. A strict build does not prove usability or runtime correctness.

## Review report and acceptance

Start with exact coverage, PR commit, baseline, and limitations. Prioritize and
consolidate findings by root cause. Each finding needs:

- Exact file/section, quote, or click sequence.
- Affected reader and concrete consequence.
- Smallest coherent fix.
- Evidence and confidence; distinguish existing defects from newly broken or
  newly recommended handoffs.

Include what works and should be preserved, resolved versus remaining findings,
and an honest merge assessment. Separate publication/backport follow-ups from
content defects. Avoid generic "improve clarity" comments without examples.

Accept the reviewed scope when readers can choose the right route, complete its
instructions, recognize success, and continue without substantive hidden
assumptions, conflicting recipes, or broken promises. If it is ready, say so;
if not, identify the remaining bounded fix rather than starting another rewrite.
