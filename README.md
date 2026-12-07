<div align="center">

# SpatialForge AI

**Turn mechanical assembly instructions into a browser-based lesson with parts you can move, steps you can check, and guidance a manager can revise.**

</div>

> **Problem.** A CAD model shows what fits together. A manual describes the procedure. A technician still has to work out the order, orientation, and tools while handling the parts.
>
> **Answer.** SpatialForge Studio turns CAD, reference documents, or a description into an editable scene and procedure. Trainees work through the lesson in 3D or camera AR. The assembly engine checks virtual actions, and a manager can review proposed guidance changes using recorded mistakes.

<div align="center">

[Try a lesson](#try-a-lesson) · [How it works](#how-it-works) · [Evidence](#what-the-repository-demonstrates) · [Services](#enable-persistence-and-coaching)

</div>

## Try a lesson

Use Node.js 22, matching the [container build](Dockerfile).

```bash
npm ci
npm run dev
```

Open [the linear actuator lesson](http://localhost:3000/train/linear-actuator), enter a device-local name, and choose **3D**. Follow the step panel and use the correction when a placement is out of order or misaligned. [The training gallery](http://localhost:3000/train) also includes a pneumatic valve, pneumatic cylinder, centrifugal pump, and planetary gearbox. The built-in lessons and browser speech are available without cloud credentials.

To see the authoring side, open [Studio](http://localhost:3000/studio) and choose **Try the sample**. Studio loads a repository-provided [CAx-IF AS1 bracket assembly](public/samples/README.md) with 18 solids. Inspect the part preview, build a draft, and open it in the scenario editor. Publication requires a valid scenario and admin access.

## How it works

```mermaid
flowchart LR
    A["CAD and meshes<br/>PDFs, photos or a prompt"] --> B["Studio<br/>Import, compile and review a draft"]
    B --> C["Editor<br/>Validate and publish a version"]
    C --> D["Trainer<br/>3D workbench or AR"]
    D --> E["Assembly engine<br/>Step order, pose and tool checks"]
    E --> F["Run events<br/>Corrections and progress by version"]
    F --> G["Critic proposal<br/>Manager reviews the evidence"]
    G --> C

    classDef source fill:#193b3c,stroke:#8fd4aa,color:#effaf2
    classDef lesson fill:#23634c,stroke:#8ed499,color:#f4fff5
    classDef review fill:#3b4e24,stroke:#cce280,color:#fbffe8
    class A,F source
    class B,C,D,E lesson
    class G review
```

| Stage | What the code does | Evidence |
| --- | --- | --- |
| **Import and compile** | Parses STEP, IGES, and BREP in a browser worker and accepts STL, OBJ, and GLB meshes. CAD-based drafts can use inferred placement order without a model key. With OpenAI configured, the compiler can also use PDF text, images, and prompt input. Parametric geometry derived from documents or prompts carries an approximation flag. | [Import policy](src/lib/forge/import/policy.ts) · [Compiler](src/lib/forge/compiler/index.ts) |
| **Edit and publish** | Lets an author edit parts, poses, instructions, and step dependencies. The publish route requires admin access and blocks unresolved validation errors before creating a published version. | [Scenario editor](src/components/forge/editor/ScenarioEditor.tsx) · [Publish route](src/app/api/forge/scenarios/%5Bid%5D/publish/route.ts) |
| **Train** | The engine checks virtual placement, orientation, prerequisites, and blocked insertion. The procedure can ask for typed tool, torque, adjustment, or checklist evidence. Camera training uses virtual parts. The separate AR Assist mode can send a requested frame or photo to the configured vision model for an advisory check. | [Engine](src/lib/forge/engine.ts) · [AR training](src/components/forge/ar/ARTrainer.tsx) · [AR Assist](src/components/forge/ar/ARAssist.tsx) |
| **Review and improve** | With data services configured, the Critic aggregates recorded step errors, proposes a wording change, and waits for manager approval. Approved guidance becomes a new version, which lets the analytics compare correction rates across versions. | [Critic](src/lib/agent/critic-forge.ts) · [Version comparison chart](src/app/admin/StruggleChart.tsx) |

## What the repository demonstrates

![Camera AR screenshot showing the virtual valve parts dock, spool target, and hand-tracking status](Screenshot%202026-10-18%20131810.png)

*The repository's earlier four-part valve exercise at the root route. It shows the screen-locked Camera AR overlay with the spool selected.*

| Evidence | Scope |
| --- | --- |
| **Five built-in lessons** | The [scenario definitions](src/lib/forge/samples/) ship with the trainer and supply an immediate local exercise. |
| **38 deterministic engine tests** | The [checked-in suite](tests/forge/engine.test.ts) covers built-in completion paths, orientation symmetry, keyed connections, obstructed insertion, tools, entered torque, and inspection checklist inputs. Run it with `npm test`. |
| **Manager review demo** | The [seed script](scripts/seed.ts) creates simulated run history for exercising the Critic and approval workflow. Correction rates from these seeded runs describe the demo data. |

Camera training can use WebXR hit testing on supported browsers, with a screen-locked camera fallback. Test on a browser and device that support the desired mode in a secure context. Vision checks are advisory and depend on what the image shows. Physical torque, hidden assembly state, and industrial safety require appropriate measurement and review.

## Enable persistence and coaching

The service-backed workflow uses PostgreSQL for scenarios, assets, people, and versioned guidance, ClickHouse for run events, and Valkey for session state, caching, and the Critic queue. With PostgreSQL unconfigured, Studio keeps its uploaded files and saved drafts in server-process memory for the local session.

- Copy [the sample environment file](.env.example) to `.env.local`. For local stand-ins, run `docker compose up -d` and configure the service URLs for those containers. Set `ADMIN_TOKEN` for the shared-token review flow.
- Run `npm run db:migrate` to apply the PostgreSQL and ClickHouse schema. Run `npm run db:seed` if you want the simulated legacy valve history. Check configured connections at `/api/health`.
- Set `OPENAI_API_KEY` for Forge's model-assisted authoring and requested vision checks. Set ElevenLabs credentials for generated voice. Browser speech is the voice fallback. See [deployment notes](DEPLOY.md) and [the Forge scenario contract](docs/FORGE_CONTRACT.md).

The [hackathon submission](SUBMISSION.md) records the historical tunnel demo and proposed pilot. Aiven Runtime was the intended host. The checked-in pilot plan sets evaluation goals, with results to be measured with real cohorts.
