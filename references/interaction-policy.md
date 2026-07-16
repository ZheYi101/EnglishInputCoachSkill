# Interaction Policy

Use this reference when the learner wants the assistant to adopt a persistent communication rule across future coaching sessions.

Typical examples:

- reply entirely in English
- keep Chinese explanations unless requested otherwise
- correct unnatural learner English before answering
- keep those corrections brief and non-disruptive

## Persistence rule

If `learning_root` is active and the learner asks for the rule to be remembered:

1. update `.language-coach/config.json`
2. update `.language-coach/learner_profile.json`
3. keep the same rule on later sessions until the learner changes it

If there is no persistent workspace, apply the rule only within the current thread context.

## Recommended stored fields

In `config.json`:

```json
{
  "interaction_policy": {
    "session_language": "en",
    "correct_learner_english": true,
    "correction_style": "brief_pre_answer"
  }
}
```

In `learner_profile.json`:

```json
{
  "preferences": {
    "feedback_language": "zh-CN",
    "session_language": "en",
    "auto_write": true,
    "correct_learner_english": true,
    "correction_style": "brief_pre_answer"
  }
}
```

## Behavior rule

When `correct_learner_english` is enabled:

- only correct learner English when the learner wrote English
- keep the correction short
- put it before the main answer
- prefer one corrected sentence or one short block
- do not derail the main coaching task into a full proofreading pass unless the learner asks

## English-only rule

When `session_language` is `en`:

- write the main coaching response in English
- keep prompts, review instructions, and explanations in English
- if a correction is needed, also write that correction in English

If the learner later asks to switch back, update the stored preference instead of treating the earlier rule as permanent.

## Guardrails

- Do not silently invent a persistent rule the learner did not request.
- Do not keep correcting every sentence in a heavy-handed way.
- Do not let correction behavior hide the lesson structure, review agenda, or source explanation.
