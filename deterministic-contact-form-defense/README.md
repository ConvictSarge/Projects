# A Deterministic, Fail-Closed Defense for a Public Contact Form

## Problem
A public-facing contact form is a classic small-business abuse surface: spam bots, scripted submissions, and the occasional attempt to replay a captured token. The fix needed to be reliable under concurrency and provably fail closed - a defense that works 99% of the time and fails open the other 1% is worse than none.

## Approach
Layered, deterministic controls rather than one clever filter: a timing/honeypot check for simple bots, phone-format validation, a human challenge (CAPTCHA-style token) with the validation function fail-closed when it can't reach the verifier, and an atomic rate limiter proven correct under real concurrency (a disposable Postgres rig fired 17 concurrent submissions and the limiter accepted exactly the right number, every time). The challenge-token check was proven against *replay* specifically: the same solved token checked twice in memory had to come back true-then-false, never true-then-true.

## Result
Targeted runtime and isolated tests, not just a design review: concurrent-load rate limiting, honeypot behavior, invalid-input handling, and - the one that actually matters for this kind of control - a real solved token proven single-use via the exact replay signature, witnessed live and independently reviewed.

## Lesson
For an anti-abuse control, "it looks right" and "it is provably fail-closed under concurrency and replay" are different claims. The second one only comes from actually trying to defeat your own control with concurrent requests and a reused token, not from reading the code.
