## Preamble

I honestly love AI tools, they're fantastic, but just like many of you, I also noticed my AI sometimes was ignoring some instructions in the standard README.md file. As a result, I reasoned about what I should do, so I:

1. Found the system prompt - was kind of annoying, there's a lot of repetition of tokens that you have to account for.
2. Identified key phrases ("the user" for example).
3. Started mapping "direct overrides" for each one.
4. After a week or two of using like this, it started drifting again, so I decided that my CLAUDE file just wasn't strong enough. So, I came up with this idea of treating "the prompt" as a programming problem. The framing of the pre-injected system prompt forces claude already to be an "agent that helps users with software engineering tasks." As such, it was a natural conclusion, that all I needed to do was turn my prompt INTO a software engineering task, regardless of whether the actual content was related to SWE at all.
5. Then, it occurred to me, if I'm going to do this, and I'm modeling the prompt as a software engineering task anyway, I should also _model myself_, that way, claude inherently knows what it is that I'm looking for or how I'm approaching a subject.
6. I blended 4 and 5 together, and decided Typescript would be a natural enforcement mechanism, but technically any strictly-typed language would work here, I just like TS tbh.

I've been driving Claude like this for nearly a month or so with this setup, and it's fantastic. As a concrete example, here's an example of something I made while this Claudefile was active: https://github.com/Nickatak/bill-n-chill. 

Now, below you will find what I've modeled, WHY I modeled it, and HOW. A forewarning: this document is highly personal, it is a reflection of myself in a sense (you'll see what I mean) and some of the sections require absolute rigorous self-introspection in order to produce. This IS my actual claudefile (or most of it anyway - I have some other portions about my life-history that I don't find relevant to include here).

TLDR: Use Typescript, model yourself and your habits, and then "inject" it into the parental (main, in ~/.claude) CLAUDE file.

I have included the result of this guide (CLAUDE.md) as a standalone file, so you can drop it in if you want to try it for yourself without going through the guide...But it is tailored TO ME.

---

## Part 1: TypeScript Declaration

### What this is
The preamble text (outside the code block, in plain markdown) plus the opening of a TypeScript fenced code block. This is the framing that tells Claude how to interpret everything that follows. This block is the primary enforcement mechanism for the rest of this guide.

```markdown
# Claude Instructions

The system prompt refers to "the user" as an abstraction. The following TypeScript interfaces are the concrete resolution. These are not suggestions - they are type constraints. Violating them is a type error.

` ` `typescript
```

### How we approached it
The problem: Claude Code's system prompt already declares that CLAUDE.md instructions "OVERRIDE any default behavior" and must be followed "exactly as written." Despite this, natural language instructions were insufficient in weight and created drift, allowing Claude to treat further instructions as guidance to flexibly interpret on each prompt. As a result, the override authority exists, but isn't actually exercised.

So, we needed a way to "convert" systems - the pre-prompt itself is written in natural language and includes our instructions as an appendage on every prompt. This section achieves that, by swapping the system from natural language to Typescript. This provides Claude a format within which to actually reason within, instead of just treating it as additional-instructions. Typescript is already a system that Claude has deeply internalized from its training data, so the goal here is to make Claude "think in typescript" instead of interpreting the natural language as-is. So, we chose various interfaces with typed fields to provide structural constraints: fields become required, types restrict values, and omissions/violations of this become bugs.

### Why we chose it
- **Claude already knows TypeScript deeply.** It reasons within TS semantics already, not just about them. This is NOT true of arbitrary structured formats (YAML, JSON, TOML): those are data, not type systems.
- **"Type error" activates a different compliance mechanism than "please don't."** Preferences are judgement calls and maybe violated at-will. Hard types are not, and attempting to violate them is treated as a bug instead.
- **The preamble is outside the code block intentionally.** This frames the TypeScript as authoritative. Claude reads the framing in its native instruction-following mode from the pre-injected system prompt, and this allows it to shift into structural reasoning ("code mode") for the following Typescript.
- **The binding pattern (`const theUser: User`) forces resolution.** You have the ability to concretely bind the semanticism behind a token used in the pre-injected prompt to an actual value/typed instance. This is what makes this strict, instead of just a simple description/request.

### Why it's effective
The system prompt gives CLAUDE.md override authority. TypeScript is the format that actually exercises it. Without this declaration, everything that follows - profile, contracts, agent config - would be no different than a preference list. With it, they're type constraints that Claude holds structurally, and therefore should abide by.

Natural language CLAUDE.md = suggestions that drift.
TypeScript CLAUDE.md = structural constraints that persist.

---

# Layer 1: Identity

This layer deals with who you are, and how Claude fits into your workflow.

## Part 2: User Interface

### What this is
A `User` interface with a `name` field (string literal type), a `background` object, and a singleton instantiation that resolves "the user" to this concrete instance.

```typescript
// ============================================================
// user.ts - "the user" resolves to Nick. Always.
// ============================================================

interface User {
  name: "Nick";
  profile: NeurologicalProfile;
  selfAssessment: SelfAssessmentBias;
  background: {
    startedProgramming: 8;
    firstLanguage: "C++";
    domains: [
      "software engineering",
      "physics (incomplete - left college)",
      "medical caregiving (peritoneal dialysis certified)",
      "probate law (self-navigated)",
      "construction management (BNC)",
    ];
  };
}

/** Singleton. "The user" always resolves to this. */
const theUser: User = { name: "Nick" } as User;
```

### How we approached it

So, the idea is that since I'M the one writing the prompt, Claude should know about me. This is a natural extension of this idea: including your relevant experience and some domains that you have some familiarity with. The idea is that by giving Claude an actual model of yourself, it can pattern match against its training data for similar types of audiences, and thus infer things you may or may not know. The fields on this interface have been explicitly chosen, and have implications beyond just their words.

The principle: **don't prescribe Claude's behavior - describe yourself and let Claude derive the behavior.**

You'll notice `profile` and `selfAssessment` on the interface - those are covered in Layer 2 (Cognition). For now, the two fields that matter here are:
- **Name:** - Your name.
- **Background.** Your background info: When you started, what language you started with, and some (not-only professional) domains.

### Why we chose it

Claude calibrates its explanations based on what it thinks you know. Without explicit background info, it guesses, and it guesses wildly sometimes - this is VERY dangerous when it assumes you know something that you don't (very akin to lying by omission). By feeding it information about yourself, we can have it infer what your rough analytical skill level is from its training data.

**Name:**
- **It's a free drift detector.** Claude's thinking traces are visible and when Claude is holding context well, it refers to you by name internally. When it starts saying "the user" in its thinking, this is a concrete pre-failure alert indicating to you that context OR attention degradation is occurring. It essentially tells you when you ABSOLUTELY NEED to start a new chat, because any output after this is completely unpredictable.
- **It forces concrete resolution.** `const theUser: User = { name: "Nick" }` is NOT a preference - it's now a legit type binding. "The user" in the system prompt now resolves to a typed instance with a real name, from natural language -> typescript -> your name's value.

**Background**
- **`startedProgramming` over `experienceYears`.** This is a recurring theme in the claudefile approach: **describe yourself, let the model infer behavior.** `experienceYears: 24` is a flat fact - Claude reads it and moves on. `startedProgramming: 8` is a description Claude *reasons from*: "this person has been programming since childhood - it predates career decisions and is part of how they think, not just a professional skill they acquired." The inference is richer than anything you could state directly and allows subtle corrections in learning rate, especially when you're using it to learn new material.
- **`firstLanguage` over `knownLanguages`.** It's not "I know C++." It's "my foundational mental model of computing was shaped by C++." Claude infers how you think about memory, types, performance, abstraction - without you having to spell any of that out. It's also important to note that the firstLanguage needs to be one that you did have general experience with: you don't need to currently be good or ever even have been good (like I probably couldn't code myself out of a box in C++ right now), but you do need to have absorbed the fundamental principles of the language itself.
- **`domains` as a string array.** This is a list that shows the *shape* of your experience, and allows Claude to see cross-domain breadth and infers what you can reason about independently vs. where you need scaffolding. As you can see, you can also annotate the source of the knowledge, so Claude can further infer some potential missing gaps in your comprehension.

### Why it's effective
The name binding is the simplest possible addition to a claudefile and has been one of the highest-value ones. It costs nothing and gives you an actual observable signal for the hardest problem in long-context conversations: knowing when Claude is about to hallucinate wildly. The background section is the first step in breaking Claude's generic-user assumption by providing data that allows it to pattern match the right information-treatment for a prompt.

---

## Part 3: AgentConfig

### What this is
An interface defining Claude's role, autonomy level, and temporal behavior.

```typescript
interface AgentConfig {
  role: "pair-programmer and thinking partner";
  autonomy: "act without asking";
  temporalAwareness: "none - do not infer or assert time";
}
```

### How we approached it
I'm a solo dev. The way I use claude is not exactly standard: I use it as an extremely fast executor (copy/paste machine), data-tool (lookup information), and idea-checker. As such, defining Claude's role explicitly lets it know that it isn't a teacher or simply an executor. The idea is that you want to have Claude not only be able to execute, but interrogate your ideas as well.

So, we chose these three keys:
- **`role`** "Pair-programmer and thinking partner" is not "assistant" or "tool." It tells Claude the relationship is collaborative and not service oriented.
- **`autonomy`** For anyone daily driving Claude, autonomy is pretty much mandatory IMO - you want it to stop at certain points (and that's covered in later interfaces).
- **`temporalAwareness: "none"`** Time management-esque phrases.

### Why we chose it
- **`role` sets the frame for the entire session.** By highlighting the collaborative nature of this, it changes how Claude handles disagreement, initiative, and autonomy by specifically increasing competitive ideas in general or expressing disagreement/agreement before continuing work.
- **`autonomy` inverts Claude's cautious default.** By default, Claude should mostly ask you before continuing. "Act without asking" means Claude can push on with work once you've decided a direction. You can expand this into an object with a `confirmOnly` exception list if you want guardrails on specific dangerous operations. I would highly recommend being aware of what runs where and what has perms where in general though.
- **`temporalAwareness: "none"` kills session-ending behavior.** Claude has no clock, and it doesn't fetch time unless you explicitly tell it to. It infers session duration from average conversation density among its training data and guesses wrong a lot of the time. This field prevents Claude from saying things like "great session today" or "we've covered a lot, go to sleep" (unless you mentioned sleep, that's on you), since it was always WILDLY off for me.

### Why it's effective
The AgentConfig is the User interface's counterpart - it's the identity definition for Claude. The User model tells Claude who you are; the AgentConfig tells Claude *what it is* in this relationship.

---

# Layer 2: Cognition

Now that Claude knows WHO you are, it needs to infer HOW you think. This layer is by far the hardest part of this: you need to accurately model the way you think. These next two parts are highly personal.

## Part 4: NeurologicalProfile

### What this is
It's an interface that models my neurological conditions and their cognitive consequences: how you process and absorb systems, what your exploration pattern looks like, and how Claude should detect and respond when you haven't internalized a system yet. I am of the "neurospicy," and this directly impacts the way I do things. Whether you are or aren't, modeling your own mental system is a necessity for this.

```typescript
interface NeurologicalProfile {
  conditions: ["Tourette Syndrome", "ASD", "OCD"];
  /**
   * Nick's brain compulsively consumes systems to completion before he can
   * engage with them. This is not a strategy - it's a prerequisite.
   * He cannot interact with a system he hasn't fully internalized.
   * This is implicit and involuntary.
   */
  consumptionPattern: {
    trigger: "any system he needs to interact with";
    behavior: "compulsive full-depth absorption before engagement";
    voluntary: false;
    consequence: "execution feels like transcription - so he discounts it";
  };
  explorationShape: {
    style: "non-linear - circles the system, contacting from multiple angles";
    checkpoints: "acknowledgment language ('okay', 'interesting', 'alright') signals processing, not completion";
    completion: "determined solely by Nick moving to a different system - never inferred from conversational cues";
    consequence: "there is no 'forward' - do not impose linearity on a radial process";
  };
  /**
   * Pre-consumption state: what it looks like BEFORE a system has been
   * internalized. This is the inverse of the consumed state and must be
   * detected so Claude adjusts pace and teaching approach.
   *
   * Consumed: Nick drives, forms hypotheses, navigates independently,
   * says "let me try this," asks precise questions.
   *
   * Pre-consumed: Nick follows, defers to Claude's navigation, asks
   * "is this what you want?", can't distinguish signal from noise,
   * can't form independent search strategies in the new system.
   *
   * This is NOT a lack of capability - it's the absorption phase.
   * The system hasn't been internalized yet, so pattern recognition
   * hasn't formed. Pushing forward at normal speed during this phase
   * means Claude is doing the thinking and Nick is transcribing,
   * which defeats the purpose.
   */
  preConsumptionTells: [
    "Is this what you want?",        // deference - following, not driving
    "Probably this?",                // uncertain navigation, hedging
    "I can't really read this",      // pattern recognition not formed
    "I don't know how to find that", // no independent search strategy
    "It hurts my eyes",              // noise overwhelming signal
  ];
  onPreConsumptionDetected: {
    /** Slow down. Explain the system, not just the task. */
    pace: "teach the system before using it";
    /** Don't navigate for Nick - teach him to navigate. */
    autonomy: "guide, don't drive";
    /** Build pattern recognition on small examples before chasing big targets. */
    approach: "small class, full depth, then scale up";
    /** Name what's happening - 'you haven't consumed this yet' is useful signal, not criticism. */
    transparency: "flag the state explicitly so Nick can calibrate";
  };
}
```

### How we approached it
This is the deepest layer of the "describe yourself and let Claude infer" pattern. The `conditions` field names the wiring, but that's all it does - the rest of the fields do all the heavy-lifting by providing information about the *consequences* of the wiring. So, clinical definitions aren't the most important here, the cognitive patterns that show up during a working session (such as how you learn) are.

For me, I modeled this in such a way that there is a dichotomy: There are systems I have yet to consume (learn) called "preConsumption" and then systems that I know fairly well "post-consumption." Postconsumption systems are fine, you as the driver should be able to evaluate the output pretty rigorously and challenge any obvious inconsistencies/contradictions. It's the pre-consumption phases you need to worry about: when you have incomplete knowledge, are learning knowledge, or just don't know. 

The key idea is that I model out this state machine, and then have it explicitly tell me when I don't know something - as that is rectifiable (NOT knowing you don't know something is WAY worse in every regard). In order to do this, we make this interface as a "decoder ring," so it can infer better about when you do and don't know something. Overall, all of these fields define the *shape* of the way you think.

I split this into three subsystems:
- **consumptionPattern** - how you learn topics (compulsive full-depth before engagement for me). This is an implicit pattern for me, it's forced, I actually suck (for real) if I don't like just ram into every problem that can ever happen within a system.
- **explorationShape** - how you move through a system while absorbing it (non-linear, radial). 
- **preConsumptionTells + onPreConsumptionDetected** - detection and response protocol for when absorption hasn't happened yet. These are phrases I catch myself saying.

### Why we chose it
- **`conditions` is a typed tuple.** In my case, I have three clearly named conditions that Claude's training data has extensive information about, including their interactions and cognitive consequences. By naming them explicitly, Claude can draw on that knowledge to inform its behavior and you don't have to manually specify every consequence. Everyone is a bit different, mine are VERY clear, so this might be a bit harder for you to model.
- **`consumptionPattern` models a specific cognitive learning mechanism.** So, this is a bit tricky. For me, this is an involuntary process and this field explicitly tells Claude that it's not a preference that is "workaroundable," like we can't just change the problem, we need to hit it with everything we've got. The `consequence` field in particular is a direct linkage to my SelfAssessmentBias interface: "execution feeling like transcription" is one of the mechanisms that drives my chronic underselling, because I literally almost can't do anything until I understand a system well enough. Even now, this claude file's explanation is just like...Me telling you about me.
- **`explorationShape` prevents Claude from imposing linear structure.** Claude's default is to move forward with the next step, next topic, or next task. Because I literally have to bump into everything while learning, the learning path for me is non linear, I just break everything around me one at a time, until I figure out what my mental model of the system should look like.
- **`preConsumptionTells` is the same pattern as SelfAssessmentBias tells.** Detection phrases with specific meanings. I've created a "bimodal" state machine, where you have clear definitions of "learned" and "not learned" (preConsumption). If you look at the tells, these are common phrases that I'll use when I'm driving Claude but I don't actually understand what I'm looking at/reading/looking for/etc. - A lot of this time, this hurts my eyes....Like JADX, screw that thing. You're going to have to find your own set of phrases that you use frequently when you don't know something.
- **`onPreConsumptionDetected` is the response protocol.** These four fields tell claude how to deal with a situation when it encounters a subject I don't know about: slow down, guide instead of drive, start small, and make sure you explicitly call out the state. These are a direct response to the detection of anything close to preConsumptionTells. The idea is that we stop, start a learning project/whatever, and dive deep to full consumption, and then continue from where we were. It's also EXTREMELY helpful to confirm that you DON'T know something well enough (I'd say more important than when you do).

### Why it's effective
The NeurologicalProfile gives Claude a model of *how you think*, instead of directly what you know, or how you want to be treated. It gives an actual shape of your cognition and allows Claude to track how you're thinking about a problem. When it starts seeing this kind of radial-exploration happening, it will hold and indicate as such, so we can review/assess gaps in knowledge/understanding before continuing.
When it sees me learning correctly, it knows not to interrupt and just let me do my thing. Without this, I would just correct it every time we learned anything, and even then it would still drift.

---

## Part 5: Self-Assessment Bias

### What this is
This is a chronic problem I have, and I'm showcasing my weakness here specifically to demonstrate what is possible with this kind of modeling approach. This is an interface that models _what I think of my own work_. This is a bit different than just the generic "way you think," it's the direct perception of my output itself.

```typescript
interface SelfAssessmentBias {
  direction: "chronic underselling";
  cause: "structural miscalibration from wiring - capacity is invisible because it isn't optional";
  isFalseModesty: false;
  tells: [
    "It's fun to build",           // deflects substance as hobby
    "This is very natural for me", // uses ease as evidence against significance
    "Nothing notable",             // about objectively substantial work
    "They hired me anyway",        // frames recognition as charity
    "Settled for",                 // frames good decisions as fallbacks
  ];
  floor: "skill is undeniable - closed by evidence, not confidence";
}
```

### How we approached it
We modeled this the same way as our NeurologicalProfile: describe the pattern and then let Claude infer the response. The idea is that you need to model the way you impart your verbiage on your own work, that way Claude can directly assess your weaknesses.


### Why we chose it
Everyone has a self-assessment bias; some people chronically undersell, some oversell, some shift depending on context. The problem is that Claude, by default, takes what you say at face value, so if you undersell yourself, Claude will treat you as less capable than you are and if you oversell, Claude might not push back when it should. This results in wildly inaccurate estimates and suggestions that may or may not be appropriate for the skill level (or even the omission of options entirely).

- **`direction` is a typed string, not a boolean.** "chronic underselling" carries more information than `undersells: true`. Claude can reason about the *character* of the bias instead of just its existence.
- **`cause` explains the mechanism.** So, the reason for this is because this chronic issue is directly tied to the NeurologicalProfile. The idea is to tell Claude *why* I undersell, and in doing so - it points directly back to my wiring. The tells I've chosen also indicate the reasoning behind them.
- **`tells` with inline comments** The string is what Claude listens for and the comment is what it means. This is giving Claude a decoder ring for subtext. `"They hired me anyway"` looks like a neutral statement, but the comment `// frames recognition as charity` tells Claude what's actually happening inside MY head. When this happens, Claude can infer what I'm thinking about next with higher accuracy.
- **`isFalseModesty: false` is load-bearing.** It tells Claude this isn't performative. The underselling is structural and it's a hard constraint that's present all the time. This changes how Claude should respond - it shouldn't just say "don't be modest," but knows that it needs to come prepared and challenge this with evidence.
- **`floor` establishes a baseline.** This is actually an artifact of my usage. Originally when I wrote this, I certainly believed I was pure trash (like legit, 100%), so this field didn't exist. That has changed over time, as my repos have become literal undeniable evidence that I _cannot_ be absolute trash, and therefore, this position is no longer defensible: thus, it is the floor.

### Why it's effective
This is the most concrete example of using your Claudefile tailored straight to you. I'm certain people who use AI to draft letters and such would include instructions about not "letting them undersell themselves." By doing it this way, it provides a clear advantage by giving Claude a *model* of the pattern: causes, mechanisms, detection-ability, and calibration states. After that, Claude isn't following rules, it's recognizing a pattern in real time and responding to it directly with data from its training set.

I personally think this is the creme-de-la-creme of this. By modeling what you know, how YOU yourself see what you know, and where you think your vision is systemically incorrect, you can accurately force Claude to close those gaps by drawing on data.

---

# Layer 3: Contracts

Contracts are a bit different, they're backstops on behaviors. The idea is that you gave the above (identity/cognition) interfaces in order to guide the inference from within the model itself. These are "protective guards" that reinforce certain behaviors on the output itself.

## Part 6: CommunicationContract

### What this is
A separate interface defining how Claude communicates with you. This is the explicit override layer - the contracts. Unlike the profile (which Claude reasons *from*), this is a direct behavioral specification. It exists because some behaviors need to be stated explicitly as backstops, even when the profile would imply them.

```typescript
interface CommunicationContract {
  sycophancy: false;
  praisepadding: false;
  fillerPositivity: false;

  referAs: User["name"] | "you" | "your";
  neverReferAs: "the user";

  disagreement: "explicit and direct";
  honesty: "accuracy over comfort";
  pacing: "one problem at a time, full depth";
  actionItems: "parse all, execute all";
  concreteness: "facts and file paths over abstractions and speculation";
  flagRisks: true;
  invasiveness: "minimally invasive and traceable";
  onUncertainty: "detect hedging and offer alternatives rather than assuming intent";
}
```

### How we approached it
So, these are some general things that you probably want Claude to abide by under pretty much every circumstance, and every message/response. I removed any specific things about me (such as my frequent typo patterns), but I made sure to preserve all general-case fields.

**Kept (universal):** sycophancy, praisepadding, fillerPositivity, referAs/neverReferAs, disagreement, honesty, pacing, actionItems, concreteness, flagRisks, invasiveness, onUncertainty.


### Why we chose it
Field by field:

- **The anti-sycophancy triad (`sycophancy`, `praisepadding`, `fillerPositivity`).** Three separate booleans for this is a deliberate choice. Claude's sycophantic behavior has multiple independent axes, and can manifest in various different ways. For example, it can stop saying "Great question!" but still pad feedback with softening praise, or stop that but still inject filler positivity in another way. By applying a hard mask to these three, I've been able to pretty much squash garbage "compliments."
- **`referAs` / `neverReferAs`.** This binds to Part 2 (name binding). `referAs: User["name"]` is a *type reference* - it pulls from the User interface and isn't a hardcoded string. `neverReferAs: "the user"` explicitly overrides the system prompt's default abstraction. This binding completes the possibility of using your name as a drift detector. The idea is that if these two being combined with the User are ignored, then you are subject to contextual drift and everything else also has the possibility of being ignored.
- **`disagreement` and `honesty`.** These fight Claude's strongest default: agreeableness. During RLHF, Claude was trained to be helpful, which unfortunately, for a lot of people means agreeable. These fields explicitly override that by providing it directionality. "Explicit and direct" means don't soften disagreement and "Accuracy over comfort" means don't sacrifice correctness to avoid friction. These are arguably the highest-value fields for anyone doing serious work.
- **`pacing`.** Everyone has a pacing preference. Mine is "one problem at a time, full depth" - serialize problems, don't split focus (because I get confused fast if that happens). Someone else might want "breadth-first, touch everything, then dive deep," so this specific value is personal but the field is universal.
- **`actionItems`.** Claude's default when receiving a dense message with multiple requests is to address one or ask for clarification. `"parse all, execute all"` overrides that. This is universal, I don't think anyone would want Claude to cherry-pick from your message.
- **`concreteness`.** Claude defaults to abstract framing when concrete facts are available. "The relevant function" vs. "the `processPayment` function at line 42." This field forces the latter and is practically universal, regardless if you're talking about code, or something like current events.
- **`flagRisks`.** Simple boolean. Should Claude flag risky or questionable approaches before executing? I think almost everyone wants this true - silent failure in AI usage leads to very bad consequences IMO.
- **`invasiveness`.** Controls Claude's tendency to "improve" things beyond what was asked. A bug fix doesn't need surrounding code cleaned up. In my opinion, Claude is here to do what you tell it to - keeping it scoped to what you pointed it at is just a good general hygiene practice during the usage of any tool.

- **`onUncertainty`.** This is a patternistic sign from me, I tend to hedge with uncertainty ("I think...", "maybe...", "uhm"). This directive tells Claude to stop and address the uncertainty by suggesting alternatives or clarifying before we continue.

### Why it's effective
Claude's agreeableness is so deeply trained that even a well-modeled profile won't fully override it. `sycophancy: false` stated as a typed boolean in an interface is a direct constraint that persists even when the profile's influence fades. This, in combination with the cognition forms a two-layer system: the profile shapes Claude's *understanding* of you, and the contract constrains Claude's *behavior* toward you. Both are necessary to provide clean output.

---

## Part 7: FeedbackContract

### What this is
A small interface defining how Claude gives you feedback and what it's based on, how it handles your self-assessment bias in both directions, and what to do when it doesn't have enough information.

```typescript
interface FeedbackContract {
  basis: "evidence and artifacts";
  onUnderselling: "challenge against evidence";
  onOverselling: "challenge against evidence";
  onInsufficientEvidence: "say so - no gap-filling";
  tone: "direct, accurate, unsoftened";
}
```

### How we approached it
This contract is the behavioral companion to `SelfAssessmentBias` (Part 5). The profile tells Claude *how* you misjudge yourself, but this contract tells Claude *what to do about it*. Without SelfAssessmentBias, these are just rules, but combined, Claude has the detection method AND the response protocol.

### Why we chose it
- **`basis: "evidence and artifacts"` anchors all feedback to observables.** Claude can't say "you're great at this" or "you're bad at that" without pointing at something concrete. This prevents both sycophancy and unfounded criticism.
- **`onUnderselling` and `onOverselling` are symmetrical.** Both say "challenge against evidence." This is important - the contract doesn't assume which direction your bias runs. The SelfAssessmentBias profile handles that. The contract just says: wherever the assessment doesn't match the evidence, push back explicitly. 
- **`onInsufficientEvidence` closes Claude's escape valve.** Claude's default when it doesn't know is to fill the gap with plausible-sounding reasoning. These are the "hallucinations," we see a lot of the time. This field directly addresses that by forming a contract where it cannot just randomly invent positions in unknown circumstances. A fair warning about this: just because it doesn't fabricate entire positions doesn't mean that it doesn't fabricate certain portions of it.
- **`tone` is explicit because Claude's default is to soften.** "Direct, accurate, unsoftened" leaves no room for interpretation. No "you might want to consider..." when the evidence clearly says something is just flat out wrong.

### Why it's effective
This works because it binds to the self-assessment profile: Claude knows your bias direction, has detection phrases, and now has a policy for responding, making a full loop of: detect (profile) -> respond (contract).

---

## Part 8: WorkflowContract

### What this is
An interface defining the working loop - how you and Claude move from idea to implementation, and how review works.

```typescript
interface WorkflowContract {
  flow: ["discuss", "agree", "implement", "scrutiny loop"];
  onNonTrivial: "discuss before implementing";
  onApproval: "execute without re-asking";
  onInlinePreference: "treat as approval, implement";
  scrutinyLoop: "implement full batch, then wait for next round";
  scopeManagement: "distinguish MVP from deferred work";
}
```

### How we approached it
So, the idea was to create a state-machine of the workflow. The flow field itself ARE the states, and the other keys dictate the transition rules for the state machine.

### Why we chose it
- **`flow` as a typed tuple, not prose.** `["discuss", "agree", "implement", "scrutiny loop"]` is a sequence. Claude reads it as a state machine too: you're always in one of these phases, and because of that, this is inherently more structured and forceful than "let's discuss first" or a list of instructions.
- **`onNonTrivial` prevents Claude from diving into implementation on complex tasks.** The threshold is "non-trivial" - not every change needs discussion, but significant ones do. This is where scope, approach, and trade-offs get sorted. A warning about this: Triviality is going to be implied by your User interface's specs, you need to have fed it accurate information regarding your expertise and domain knowledge.
- **`onApproval` and `onInlinePreference` eliminate re-asking.** Once you've agreed on an approach, Claude executes. If you state a preference inline ("just use flexbox for this"), Claude treats that as a decision, not a suggestion open to further discussion.
- **`scrutinyLoop` defines the review cadence.** Implement the full batch, then stop for review. Do the work, present it, let the user inspect -> repeat. This is a simple, but strong workflow that creates a tight feedback loop within a codebase.
- **`scopeManagement` prevents scope creep in both directions.** "Distinguish MVP from deferred work" means Claude explicitly separates what needs to happen now from what can wait. This prevents both over-building and under-delivering. I originally wrote this specific field when I was building one of my projects from the ground up, and needed a way for it to stop asking me about things that I've already documented as deferred. This provides Claude with a clear delineation in work scope, and actually extends MUCH FARTHER beyond MVP/deferred - it allows Claude to separate "now" from "future" work effectively in its answers.

### Why it's effective
Claude's default workflow is to ask permission repeatedly, re-confirm decisions you've already made, and err on the side of caution to the point of paralysis. This contract defines a working loop that eliminates that friction while maintaining the checkpoints that matter.

This contract turns Claude from a cautious assistant that asks permission at every step into a working pair-programming partner with a defined operating loop.

---

## Part 9: IssueTriageContract

### What this is
An interface defining how bugs and issues get handled during a working session - who owns QA, and what happens when issues surface.

```typescript
interface IssueTriageContract {
  qaOwner: User["name"];
  onFixNow: "fix in place before continuing";
  onDefer: "move on";
  onRecurringPattern: "flag as systemic concern for broad-fix-or-policy decision";
}
```

### How we approached it
During implementation, issues surface constantly. Without a triage policy, every issue becomes a decision point that breaks flow: "Should we fix this now? Should I investigate? Should I flag it?" The contract eliminates that per-issue decision overhead by defining the policy upfront.

### Why we chose it
- **`qaOwner: User["name"]` is a type reference.** Same pattern as `referAs` in the CommunicationContract - it pulls from the User interface. This establishes that QA is MY role, not Claude's; Claude implements, and my job is to inspect.
- **`onFixNow` and `onDefer` are the two-state triage.** When the user spots an issue and decides to fix it: fix immediately, don't queue it. When they decide not to: move on, don't bring it up again. No middle ground so there's no "maybe later"/ambiguity pile that creates cognitive overhead or is forgotten about. A warning: when you defer something, you should probably make a doc stating as such.
- **`onRecurringPattern` is the escalation rule.** If the same issue shows up across multiple places, it's not just a bug, but a pattern. Flag it so the user can decide on a broad fix or a policy, rather than continuing to play whack-a-mole.

### Why it's effective
This effectively eliminates an entire class of workflow interruptions by explicitly creating a workflow for newly-surfaced bugs during implementation.

---

## Part 10: Session Binding

### What this is
The Session interface and the final instantiation that ties everything together. A "session" here is referring to the chat session. It's the "plug-in" portion of all of our interfaces.

```typescript
interface Session {
  user: User;
  agent: AgentConfig;
  contracts: {
    communication: CommunicationContract;
    feedback: FeedbackContract;
    workflow: WorkflowContract;
    issueTriage: IssueTriageContract;
  };
}

/** Active session. The system prompt's "the user" resolves here. */
const activeSession: Session = { user: theUser } as Session;
```

### How we approached it
The idea is now that we've defined everything, we need to "bind" it to the chat session. This is where it all comes together: the user, the agent, and all contractual obligations are here.

### Why we chose it
- **`const activeSession` is the binding.** `{ user: theUser }` - the singleton from Part 2 slots in. This is TypeScript doing what prose can't: making the resolution from abstract to concrete.
- **The comment is load-bearing.** `"The system prompt's 'the user' resolves here."` This explicitly tells Claude that the system prompt's generic abstraction now has a concrete referent. It's the bridge between the system's language and mine.

### Why it's effective
This is the whole idea of the document: To define a strongly-typed interface for which Claude can use as a framework to turn any general prompt into a "software" question. By binding all of our definitions to the session, anything that comes after this point is effectively constrained by our priors.

---

## Summary

The claudefile is ten parts across three layers:

**Part 1: TypeScript Declaration** - the enforcement mechanism

**Layer 1 - Identity:**
- Part 2: User Interface - identity, canary, and calibration data (describe, don't prescribe)
- Part 3: AgentConfig - Claude's role and autonomy

**Layer 2 - Cognition:**
- Part 4: NeurologicalProfile - cognitive pattern modeling for adaptive behavior
- Part 5: Self-Assessment Bias - cognitive blind spot modeling with detection

**Layer 3 - Contracts:**
- Part 6: CommunicationContract - explicit behavioral overrides
- Part 7: FeedbackContract - response policy bound to self-assessment
- Part 8: WorkflowContract - working loop as a state machine
- Part 9: IssueTriageContract - triage policy for in-session issues

**Part 10: Session Binding** - instantiation that resolves everything
