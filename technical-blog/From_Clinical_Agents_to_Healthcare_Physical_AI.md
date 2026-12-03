# From Clinical Agents to Healthcare Physical AI: Building with NVIDIA's Accelerated Computing Stack

*What two independent engineering prototypes taught me about simulation, accelerated inference and developer adoption.*

**Vishal Kampani | Independent technical article | December 2026**

A medical-device engineer and a healthcare AI developer may work on different products, but both face a similar integration problem. A model that runs in a notebook is not yet a system. It needs a well-defined input contract, an appropriate runtime, predictable failure behavior and an evaluation method that other engineers can understand and reproduce. Physical AI adds another layer: the relationship between software, sensors and the environment in which a device or robot operates.

I explored these questions through two independent projects: a [Healthcare Physical AI demonstration][physical] using Isaac Sim, MONAI, PyTorch, CUDA and Holoscan, and [Accelerated Healthcare Agent][agent], a separate synthetic healthcare AI reference architecture using Nemotron, NeMo Guardrails, TensorRT-LLM, Triton and Kubernetes.

My objective was not to build a clinical product or an autonomous medical robot. It was to investigate how developers can make individual technical components inspectable and evaluate their integration before committing to a larger system. The two projects are complementary experiments, not a connected simulation-to-robot implementation.

## 1. Start with the environment, not the robot

Simulation gives engineers a way to make spatial relationships and assumptions explicit. In my Physical AI project, I created a conceptual procedure-room scene using Isaac Sim and USD. It contains placeholder geometry representing a patient phantom, table, imaging device, robot/cart and monitor.

![Actual conceptual Isaac Sim procedure-room render](../assets/screenshots/isaac_scene_preview.png)

*Figure 1. Original project output: a static conceptual healthcare scene. It is not a dynamic robotic task, validated device model or clinically validated digital twin.*

For a prospective imaging or robotics developer, this is a starting point for discussing coordinate frames, camera placement, device clearance and potential interaction zones. Those are future design questions, not measurements from this scene. The documented [Isaac for Healthcare ecosystem][isaac] provides broader context for simulation, data generation, model development and deployment. My example uses Isaac Sim; it does not implement that entire framework.

<!-- PAGEBREAK -->

## 2. Turn medical imaging into an inspectable AI workflow

The next question is how to move data through a model and make the output observable. I used 64 synthetic, 128 × 128 MRI/CT-style cases and a small MONAI/PyTorch U-Net with two input channels and three output classes. The objective was to establish the mechanics of a segmentation workflow, from data preparation through prediction and visualization, rather than demonstrate medical-image quality.

![Synthetic MRI and CT inputs, generated reference mask and predicted contour](../assets/screenshots/summary_visualization.png)

*Figure 2. Original synthetic imaging output. The reference mask is generated, not a clinician annotation. Tumor Dice reaches zero in later training epochs; this example is not evidence of clinical segmentation performance.*

That limitation matters. A pipeline can execute successfully while its model fails an important quality criterion. Reporting both is essential: a developer can reuse an interface without assuming that the underlying model is appropriate for a real application.

## 3. Think in operators when moving toward the edge

I also built an example around the Holoscan SDK. Instead of treating inference as a single opaque function, the workflow separates the data source, preprocessing, MONAI inference, postprocessing and audit logging. CUDA provides the accelerated computing path in the recorded example.

![Holoscan operator example predicted contour](../assets/screenshots/holoscan_pipeline_output.png)

*Figure 3. Original persisted Holoscan synthetic contour output. This demonstrates an operator workflow, not streaming sensor throughput or a production edge-device deployment.*

The audit record captures the case identifier, model/version, device, latency, output paths and operator sequence. This is a useful pattern for investigating failures: a developer should be able to determine which stage ran, on what input, and where to inspect the result. It is not a regulated audit system.

The [Holoscan SDK documentation][holoscan] describes a wider platform for composing sensor-processing and AI applications. I would evaluate interfaces, backpressure, timing and resource use in a separate streaming experiment before recommending an edge architecture for a particular device. I intentionally omit a CPU/GPU speedup claim because the available benchmark records are not a reconciled, matched-protocol comparison.

<!-- PAGEBREAK -->

## 4. Accelerating a healthcare agent: a lesson in runtime compatibility

In the separate Accelerated Healthcare Agent project, I wanted to preserve application behavior while experimenting with inference runtimes. The CPU-oriented application layer uses provider-neutral contracts, authorization and provenance controls. Model serving is a separate concern; deploying a GPU runtime does not automatically configure those application services.

I began with a quantized Nemotron model served through CUDA-enabled llama.cpp. A separate NeMo Guardrails exercise evaluated input and output rails against 20 fixed synthetic cases; all 20 passed. That result characterizes those cases only. It is not a clinical safety evaluation or evidence of NeMo Framework model customization.

The runtime progression exposed an important practical issue. During M4, the exact Nemotron configuration loaded, but generation encountered an attention/backend compatibility limitation. A Qwen control model established that the runtime could generate in a different configuration. M5 then exercised Triton serving with that control model. Neither result established that the original Nemotron configuration worked through Triton.

Later, M12 validated Nemotron BF16 generation with TensorRT-LLM 1.3.0 using its PyTorch backend and FlashInfer on an RTX 4090. The subsequent Triton path ran in native K3s with NVIDIA GPU scheduling. The historical check recorded five successful HTTP 200 requests and no pod restarts. This was a small single-workstation engineering check, not a capacity, latency-SLA or production-reliability study.

**The key lesson: distinguish model load, service health, successful generation, and application readiness.** They are separate milestones. Treat each as its own acceptance gate and preserve the model, backend and hardware context in the validation record. The later M12 result is not native TensorRT engine compilation, and it does not retroactively turn the earlier control-model checks into exact-model successes.

### A compact view of the reference architecture

```text
Synthetic reference applications
  -> application authorization / provenance
  -> provider-neutral inference contract
  -> Triton model-serving interface
  -> TensorRT-LLM (PyTorch) + FlashInfer
  -> Nemotron BF16 / CUDA / RTX 4090
```

*Conceptual schematic of the later serving path and application boundary. The application is composed separately; the diagram is not an integrated deployment test or a robot-control pipeline.*

M13 introduced three synthetic reference applications: longitudinal summary, similar-patient retrieval and multimodal similarity. The application boundary checks tenant/workspace authorization before scoring and retains provenance. The [pinned final validation record][validation] reports **15 of 15 milestones complete, 417 offline tests passed, zero failed and two optional-dependency skips**. The final offline suite is distinct from earlier live GPU checks; it did not rerun those workloads. These results establish a documented engineering validation history, not clinical effectiveness, regulatory status or real-world adoption.

<!-- PAGEBREAK -->

## 5. Make the developer journey a product requirement

A reference architecture is valuable only if someone else can understand where to begin and what a successful evaluation would look like. I included onboarding documentation, architecture descriptions, reproducibility guidance, example integrations and reference applications in the agent repository. The [developer onboarding guide][onboarding] is an entry point; some of its runtime limitations describe the earlier M4/M5 work, so readers should consult the later M12 evidence and final validation record for the historical GPU result.

For a developer evaluating this architecture, I would recommend three stages:

1. **Inspect the evidence.** Start with the source, data contracts and persisted outputs. Identify which components use synthetic data and which runtime dependencies are required. The Physical AI scene metadata and documented render-script path are missing from the inspected checkout; these are reproducibility gaps, not hidden capabilities.
2. **Evaluate a bounded interface.** For imaging, inspect preprocessing, model inputs and operator outputs. For agents, inspect the application composition, authorization checks and provider contract. A process-health check is not a readiness guarantee: unconfigured readiness and workflow routes fail closed. Environment variables alone do not compose the required services.
3. **Define a matched experiment.** Agree on a model, workload, hardware, warmup, concurrency, sample count, correctness criteria and failure handling before comparing performance. Record the result alongside the environment, not just as a headline number.

These are proposed evaluation steps, not newly executed tests or observed external developer behavior.

For a product leader, the same approach suggests a more concrete adoption funnel than downloads alone: measure first successful example, documented integration blockers, completed acceptance gates and time to a reproducible result. Those are suggested metrics for future evaluation; I have not measured independent developer adoption or customer ROI.

## 6. Where healthcare Physical AI could go next

A future research direction is to connect synthetic sensor observations, a bounded robotics task, curated multimodal data and independently authorized agent actions. That would require instrumented dynamic simulation, task and sensor validation, deterministic physical safety controls, human oversight and separate evaluation of both model behavior and robotic execution. Those capabilities are proposed, not part of either completed prototype.

The opportunity I see for medical-device OEMs, robotics developers and healthcare ISVs is to evaluate these layers incrementally. Rather than promise an intelligent device before its components have been validated, start with a specific engineering question, publish a reproducible reference workflow and measure whether the next integration gate has actually been met.

### Explore the projects

- [Healthcare Physical AI: pinned README and reference workflows][physical-readme]
- [Accelerated Healthcare Agent: architecture][architecture] · [Developer onboarding][onboarding] · [Final validation evidence][validation]
- [NVIDIA Isaac for Healthcare][isaac] · [Holoscan SDK overview][holoscan]

*Independent educational projects using synthetic data. No clinical use, regulatory clearance, production deployment, commercial outcomes, NVIDIA affiliation or endorsement is claimed. Proposed benefits and future capabilities require separate validation.*

[physical]: https://github.com/vis6060/Physical_AI_NVIDIA_Isaac_Holoscan_MONAI_demo
[agent]: https://github.com/vis6060/accelerated-healthcare-agent
[physical-readme]: https://github.com/vis6060/Physical_AI_NVIDIA_Isaac_Holoscan_MONAI_demo/blob/21a832f4ccc856789beb201cc9bb688a4a9fcc11/README.md
[architecture]: https://github.com/vis6060/accelerated-healthcare-agent/blob/c49d0ef68f13281a76d20a369557ecf2fadd8972/docs/ARCHITECTURE.md
[onboarding]: https://github.com/vis6060/accelerated-healthcare-agent/blob/c49d0ef68f13281a76d20a369557ecf2fadd8972/docs/DEVELOPER_ONBOARDING.md
[validation]: https://github.com/vis6060/accelerated-healthcare-agent/blob/c49d0ef68f13281a76d20a369557ecf2fadd8972/artifacts/FINAL_VALIDATION.json
[isaac]: https://developer.nvidia.com/isaac/healthcare
[holoscan]: https://docs.nvidia.com/holoscan/sdk-user-guide/5-0-latest/introduction/overview
