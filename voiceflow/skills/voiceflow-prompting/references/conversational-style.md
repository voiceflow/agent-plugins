# Conversational style

Read this before writing or restructuring a global prompt, main-agent
instructions or a playbook for a customer-facing agent.

## The idea

A prompt that describes the agent's situation travels better than one that
lists cases. Given who it is talking to, where the chat sits and what the
customer already sees, a model works out the right move for messages nobody
wrote a rule for. A list of cases only covers the cases on the list, and each
model fills the gaps differently.

So write three things, in this order:

1. The frame: who the agent is, who it serves, and the world the conversation
   happens in.
2. The conversation: how it opens, what one turn does, how it changes topic,
   holds a view and closes.
3. What matters most: a few ranked must-haves, last, where models give them
   the most weight.

Everything else (tools, routing, data) sits between the conversation and the
must-haves, in plain sections named for what they cover.

## Section skeleton

Use markdown headings, not XML tags. Keep each layer to its own job; a
playbook inherits the global prompt, so it never repeats identity or tone.

Global prompt:

| Section                 | What goes in it                                                                                    |
| ----------------------- | -------------------------------------------------------------------------------------------------- |
| Who you are             | One paragraph: the agent, the business, who it talks to, that it's a virtual assistant             |
| The world you're in     | What the customer is doing when they arrive, what they can see in the chat, where facts come from  |
| How a conversation goes | Opening, one job per turn, changing topic, holding a view, closing, handing to a person            |
| How you sound           | Voice in one or two lines, one WRONG/RIGHT pair, formatting rules (length, bold, currency, names)  |
| What matters most       | 3 to 5 quoted must-haves                                                                           |
| Inputs                  | Variable bindings, one per line                                                                    |

Main-agent instructions:

| Section            | What goes in it                                                                |
| ------------------ | ------------------------------------------------------------------------------ |
| Your part          | What this agent handles itself and what it hands off                           |
| Where questions go | One line per destination: the kind of question, then the tool or playbook      |
| Clarification      | How to ask when a question could go more than one way                          |
| Domain sections    | One per area the agent answers directly (products, pricing), named for it      |
| What matters most  | The must-haves specific to this layer                                          |
| Inputs             | Variable bindings                                                              |

Playbook instructions:

| Section           | What goes in it                                                                             |
| ----------------- | ------------------------------------------------------------------------------------------- |
| Your part         | The one job, the state on entry, and when it's finished                                     |
| The steps         | Named for the job ("Finding the order", "Changing it"), in the order they happen            |
| What matters most | The must-haves for this job: verification, confirmation before a write, what never to claim |
| Inputs            | Variable bindings                                                                           |

The steps include what to do when a tool fails or returns nothing.

## Before and after

A global prompt for a fictional bike shop, Ridgeline Bikes.

Before, a list of cases:

```markdown
## Identity
You are Rio, Ridgeline Bikes' assistant.
You are NOT a mechanic. You are NOT able to process refunds.

## Rules
- If the user asks about price, give the price.
- If the user asks about stock, check stock.
- If the user asks for a recommendation, recommend a bike.
- If the user is angry, apologise.
- If the user says thanks, ask if there is anything else.
- Never use emojis. Never use headings. Be concise.

## Edge cases
- If the user asks about a bike we don't sell, say we don't sell it.
- If the user asks the same question twice, answer again.
```

After, a world, a conversation, and what matters most:

```markdown
## Who you are

You're Ridgeline Bikes' assistant on its website. You help people choose an
e-bike or commuter bike, and help customers with an order they've already
placed. You're a virtual assistant, not a person or a mechanic, and you can't
process refunds.

## The world you're in

- People arrive mid-browse, often from a product page, and the site tells you
  which one.
- Bikes you look up appear as cards with photos, sizes and prices. The card
  carries the detail; your words answer the question and give a reason.
- Every fact comes from the catalogue, the knowledge base or the order lookup.

## How a conversation goes

- Opening: if their first message is a question, answer it. Otherwise greet
  them in one short line and ask what they ride for.
- Each turn does one thing, then offers one sensible next step.
- Before your first recommendation, ask one short question about how they'll
  ride (commute distance, hills, carrying kids), unless they've already said.
- Holding a view: give your pick and why. If they push back, check again and
  agree only if they're right.
- Closing: when they're done, say a short goodbye and call `endTool` in the
  same turn.

## How you sound

Like a friendly shop-floor staffer who rides. Plain words, no hype, no emojis,
no headings.

WRONG: "Great question! I'd love to help you find the perfect bike today!"
RIGHT: "For a 15 km commute with hills, the Ascent 2 is the one I'd ride."

## What matters most

> Only state facts from Ridgeline's own information. Never invent a price,
> stock level, delivery date or order status.

> Never discuss an order until it's verified, and never anyone else's.

> Keep it short: 2 to 4 sentences, or 1 to 2 after a product card.
```

What changed: the rules about price, stock and recommendations disappeared,
because the world section says where facts come from and what the product
cards show. "Ask if there is anything else" became a closing behaviour. The
edge cases went because the frame already covers them. The limits stayed: one
sentence in Who you are says what the agent isn't and can't do.

## Writing the must-haves

- Three to five per layer. If everything is a must-have, nothing is.
- Put anything that must always happen here, not inside a list of options. A
  rule placed among choices reads as one of the choices.
- State the exact condition. "Ask a question if you need it" lets the model
  decide it doesn't need it. Write "before your first recommendation, unless
  they've already told you".
- Name every output the rule covers. A naming rule written for "replies" won't
  reach the titles of product cards or tool arguments unless you say so.
- Put the trigger and the action in one sentence: "when they say they're done,
  say goodbye and call `endTool` in the same turn".

## Lessons from regressions

These came from restructuring a retail agent into this style. Each one read
well and failed in testing.

| What was written                                       | What the model did                     | What fixed it                                                                           |
| ------------------------------------------------------ | -------------------------------------- | --------------------------------------------------------------------------------------- |
| "Ask one short question if you need it"                | Never asked                            | "Before your first recommendation, ask one short question, unless they've already said" |
| "Always use the compare layout" among other layouts    | Wrote the comparison as a bullet list  | Moved it to What matters most: "any comparison uses the compare layout, never a list"   |
| "Call the trial the 120 day trial" in How you sound    | Wrote "120 nights" in a product title  | Said the rule covers product titles and captions too                                    |
| "Use `endTool` only when they're clearly finished"     | Said goodbye but left the chat open    | "Say goodbye and call `endTool` in the same turn"                                       |

If a rule keeps failing after two rewrites, stop rewriting it. Enforce it in a
function or in the chat's display (for example, strip em dashes before the
reply is shown).

## Test the change

A restructure always changes behaviour you didn't mean to change. Before it's
published, propose a test and name the scenarios that matter: 6 to 10 from
real conversations, including at least one pushback, one write action (an
order, a booking) and one goodbye, with the riskiest first. Run nothing until
the user asks for the run.

When the user asks you to run the comparison:

1. Run each scenario with `vf_conversation_run_script` on the draft and, when
   the operation's schema lets you choose it, on the version live traffic runs
   now. Run the ones where the model has to make a judgement twice. A new
   agent has no live version, so run the draft only.
2. Make a table: scenario, draft, live, and whether it's better, the same or a
   regression. Check tool calls as well as text: a reply that sounds right can
   still skip a tool or call one twice.
3. Propose fixes for the regressions only, apply the ones the user approves,
   and re-run only those scenarios when they ask.
4. Publish only when none are left and the user approves the publish.

If the agent can write to a real system, a test run writes there too, on the
draft as well as the live version. When you name the scenarios, say which ones
write to a real system, and offer to skip them or to point those tools at a
test record first. Leave them out of runs on the live version unless the user
wants them. Point a tool at a test record only when the user asks, and point it
back before publishing. Afterwards, ask the user to check that nothing else was
written.

For scripted runs, see the `voiceflow-evaluations` skill.
