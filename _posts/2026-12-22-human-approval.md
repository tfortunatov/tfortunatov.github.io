---
title: "When Human-in-the-Loop Becomes a Security Risk"
kind: Engineering note
summary: "What can a person actually verify before clicking Approve?"
description: "When an AI agent asks for approval too often, people stop reading what they approve. Why that is an architectural problem, and which mechanisms can address it."
---
<p>Human approval is often presented as a fundamental safety mechanism in agentic AI systems.</p>
<p>But what happens when an AI agent requests approval so frequently that the human stops paying attention?</p>
<p>Imagine an engineering agent requesting confirmation for every directory creation, file inspection, test execution, and routine shell command.</p>
<p>Eventually, the user develops a habit of approving requests without meaningful review.</p>
<p>Consider another scenario.</p>
<p>An agent generates a shell command hundreds or even thousands of characters long, presented as a single line that wraps across an entire terminal screen, without meaningful formatting, indentation, or separation of individual operations.</p>
<p>The command does not even need to be intentionally obfuscated. Poor readability alone can make meaningful human review impractical.</p>
<p>Now imagine that a destructive operation is buried somewhere within that command.</p>
<p>The user clicks Approve.</p>
<p>The system records human authorization.</p>
<p>But was that authorization genuinely informed?</p>
<p>This is not simply a user interface problem. It is an architectural problem involving approval fatigue and the practical limits of human oversight.</p>
<p>I believe agentic systems should address it through several complementary mechanisms:</p>
<ul><li>Automatic authorization of routine, low-risk operations within predefined boundaries.</li>
<li>Independent analysis of proposed actions, their necessity, scope, and potential consequences.</li>
<li>Deterministic enforcement of permissions and security policies.</li>
<li>Decomposition of complex commands into independently verifiable operations.</li>
<li>Proper formatting and presentation of commands submitted for human review.</li>
<li>Human-readable explanations of consequential actions before requesting approval.</li>
<li>Explicit rejection of prohibited operations, regardless of routine user confirmation.</li></ul>
<p>One architectural approach I am exploring is introducing a coordination layer between executing agents and the human operator, supported by a deterministic permission broker.</p>
<p>The coordinator evaluates proposed actions and their relevance to the assigned task. The permission broker enforces operational boundaries. The human retains authority over consequential decisions.</p>
<p>Importantly, the coordinator itself must remain subject to enforceable restrictions.</p>
<p>Human attention is a finite system resource. We should manage it with the same engineering discipline we apply to computational resources, execution budgets, and access permissions.</p>
<p>Every unnecessary approval request reduces the effectiveness of subsequent approval requests.</p>
<p>The objective is not to remove humans from decision-making.</p>
<p>It is to ensure that when a system requests human attention, that attention is genuinely necessary.</p>
<p>Human-in-the-loop should be a mechanism for meaningful oversight, not a mechanism for transferring responsibility.</p>

<div class="sources"><a href="https://lnkd.in/p/e3bKaR-8">LinkedIn post ↗</a></div>
