# Emergent Personality Traits in AI Agentic Systems Phase I: The Build So Far

**Michael Goldsmith | Technical case study | December 2026**

I set out to build a self-hosted assistant that could live outside a chat window. I wanted it to talk and listen, see what I asked it to look at, use tools, and continue useful work when I wasn’t actively talking to it. I also wanted to study what kinds of behavior appear when one system has those abilities over time. To do that, I needed an assistant I could inspect and modify, not just an API I could call.

The work grew into a platform. I built the infrastructure, the deployment process, the model-serving stack, the application that decides what each model sees and can do, and the interfaces used to interact with and administer the system. Here’s how it got there.

## 1. From a lab server to a repeatable deployment

I built the platform around a Dell Precision workstation running Proxmox. The core AI services run in a VM; a separate edge VM handles selected external integrations. The current core has three 32 GB Tesla V100s and an RTX 3070 passed through to it. Getting to that configuration involved physical expansion, power and cooling, PCIe device assignment, GPU-to-GPU communication, and a lot of decisions about what should run in GPU memory versus system RAM.

I chose native services where practical and used Ansible to describe how they should be installed and configured. That meant deployment work on models, runtimes, providers, databases, monitoring, and the configuration that ties them together. I learned to distinguish three different claims: a role deployed, the unchanged role reran without making changes, and a clean machine can reproduce the whole system. The September checklist records an August 29 composed playbook run and later focused reruns. I don’t assume a passing run from then proves every change I’ve made since.

Operations were part of the build, too. I wired up service health checks, metrics and dashboards, centralized logs, and scheduled PostgreSQL backups with checks visible in Admin. I wanted to be able to tell what was running, why something had failed, and when I last had usable backup evidence. A backup file passing an integrity check is not the same as rehearsing a full restore.

## 2. August–September: Build the application around replaceable models

I kept the assistant’s identity and state outside individual models. The conversational model, deeper reasoning, coding assistance, embeddings, speech recognition, and speech synthesis are different jobs. Models can be assigned to those jobs, with different context and generation settings. I can replace an engine without rebuilding the assistant or discarding its tools and personality. The conversational engine changed over the life of the project; it currently uses Qwen4-35B-A3B through llama.cpp.

The orchestration layer coordinates the context builder, model selection, tool access, job execution, and delivery. PostgreSQL holds durable records, with Celery and Redis supporting background execution. I built support for scheduled work, cancellation and recovery, and receipts that distinguish a completed action from a request that is merely queued or whose outcome is unknown.

I also built a FastAPI and React Admin console. It brings together people and identities, permissions, resources, models and feature assignments, personality revisions, integrations, scheduled activity, logs, and recovery information. The installer and configuration work use the same idea: explain what each feature does, let the operator choose it, and preserve those choices through changes. The **POTaTOS** profile is one part of making the project adaptable to hardware other than my own.

By September 13, my master checklist contained **606 tracked rows**, covering everything from decisions and acceptance tests to working features and deferred ideas. That count is a record of the scope of the project, not a claim that 606 features were complete.

## 3. September: Connect the assistant to people, tools, and a place

A tool had to do something real. I connected Google Calendar and Gmail, web search, workspace files, push notifications, and Home Assistant. The application had to know what a tool could do, whether it was allowed in the current session, and whether it actually succeeded. A calendar fetch failing must not be reported as an empty calendar. A provider accepting a notification must not be reported as somebody having read it. Those differences shaped how I built the integrations and what I asked the assistant to report back.

I built a resource registry and a live view of state from Home Assistant. It includes a logical map of spaces and the devices and sensors attached to them. The assistant can use the map and current readings together rather than infer a room from a device name. It also needs to know when not to draw a conclusion: a missing occupancy reading isn’t evidence that a room is empty. Routine polling and small fluctuations don’t need to become stored events, prompt text, or reasons to interrupt someone.

Voice became another way to reach the same assistant. The reference Windows endpoint sends microphone audio to the server, where speech activity detection, Whisper transcription, and Piper synthesis form the conversational loop. I tested an explicit handoff from chat to voice: the assistant recalled a detail from the earlier exchange after the switch. The project had to distinguish the person speaking from the microphone or endpoint they happened to use. A speaker match is evidence, not an unrestricted grant of access.

I also developed document retrieval separately from personal memory. The September document test used Docling, LlamaIndex, local embeddings, and Qdrant, with source information carried through to retrieval. That was a bounded knowledge test. Exact records, working conversations, document search, and permanent autobiographical memory are different kinds of information, and I don’t want to force them all into the same store or load them all into every reply.

## 4. Fall: Make it possible to work between conversations

The Executive process gives the assistant a way to deliberate and take on useful work without an active chat turn. It can run tasks, record outcomes, and decide when it is worth contacting someone. I wanted it to have room for initiative without turning every event into an interruption.

One design consequence was separating notification from conversation. A push can get my attention, but it isn’t the substantive exchange. I built a path for the assistant to start a private conversation, and I want a reply in chat to carry the context of what prompted the outreach. The **Curiosity Corner** is another example: a question can start with the assistant rather than with me asking it to come up with one. This kind of behavior is one reason the system is interesting to study; it isn’t, by itself, proof of emergence or of any particular explanation.

This work also exposed the downside of giving a model too much raw operational history. I want it to have a useful summary of what it was doing, its recent attempts to contact me, and any current problem worth addressing. I don’t need a transcript of thousands of background calls in a chat request. I keep the ability to look up detail without making it the default input.

## 5. December: From camera snapshots to progressive video and live desktop work

An early selected-camera test completed **16 of 16 interpretations over five minutes**. That showed sampled viewing worked, not that the model could handle an incoming video stream. I wanted the conversational model to see the frames itself, without a separate vision model narrating the scene.

On December 8, Qwen4-35B-A3B running in llama.cpp identified a color change in **5.68 seconds** from a live-paced source. An encoded MPEG-TS test returned in **6.53 seconds**. A camera test returned in **6.12 seconds**, before the requested viewing window ended. A separate ten-second test processed all 40 sampled frames in **15.59 seconds**. That distinction matters: answering a useful question before a feed ends is possible, but these tests don’t show that every frame can be processed at playback speed. [Published experiment and setup notes](https://huggingface.co/Qwen/Qwen4-35B-A3B/discussions/117).

Desktop vision took a different integration. I tested a live desktop view, added a cursor marker, and corrected the coordinate mapping between what the assistant saw and where it was pointing. The test wasn’t a polished demo: it was opening image properties, saving a file in Notepad, and navigating Chrome. Those ordinary tasks exposed whether the view was current and the controls lined up with what was on screen.

I also built a layered drawing workspace. The assistant can draw individual shapes and strokes, work with layers, save the canvas, and reopen it later to continue. The first landscape it finished used purple mountain ridges and an orange moon. What mattered to me was that the result stayed editable and the assistant could return to the same work, not just generate another image from a prompt.

## 6. Current work: Make the whole system feel as fast as it should

Latency is one issue in an assistant that’s already in daily use. I measure from sending a message to **first readable text**, then break the wait into transport, application preparation, prompt processing, and delivery. I’m testing normal follow-ups while the Executive is running, with the normal context still present.

The measurements showed several independent problems. A conversation could match thousands of tokens already in cache, but the model couldn’t always resume at a useful checkpoint. Stable tool definitions were being processed again. The application was rewriting an entire conversation to save each new message. Changes to each of those paths had to be tested separately. For example, switching to append-only history cut the two saves around a live exchange from **1.13–1.41 seconds to 65 milliseconds**. The visible replies in that sample still took longer, because calendar and presence changes forced the model to process more input. I kept the measured improvement and didn’t call it an end-to-end win.

My current target is under five seconds to first readable text in ordinary chat. After latency is where I want it, I’ll enable persistent memory. The memory layer is installed, but permanent capture and recall are still off; working conversation context is already in use. These are the last major steps I’m focused on, not a redesign of the assistant.

## What I built this to find out

The project lets me study a system over time instead of judging it by a handful of model responses. I can examine what it does with current information, whether it follows up appropriately, how its behavior changes when I replace a model or enable a capability, and where it confuses an intention with a completed action. The useful part is being able to inspect those differences and test what caused them.

Six months of work went into the pieces that make that possible: the hardware and service deployment, the model roles, the tools and permissions, the admin interface, the background process, the interaction and memory boundaries, and the voice and visual interfaces. The chat window is simply where I encounter the result.
