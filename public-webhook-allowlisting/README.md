# Locking Down Publicly-Reachable Automation Webhooks

## Problem
A set of automation "run now" webhooks, including a couple of destructive ones, were reachable from the public internet by URL. That's a common shape for home-lab/small-business automation (you want to trigger a job from your phone), and it's also a real exposure if the URL ever leaks.

## Approach
I applied IP allow-listing at the edge for each hook rather than trying to add authentication inside every automation individually, scoped to the small set of hosts that should ever call them. Then I verified the boundary empirically from both sides: a 403 from a non-allow-listed address for the sensitive hooks (without ever actually triggering them), and a 200 from an allowed host for the safe, read-only ones.

## Result
The public edge now rejects the sensitive hooks from anywhere off the allow-list, confirmed by a real request from an unlisted address, not just by reading the config.

## Lesson
"It's just a webhook URL, nobody will guess it" isn't a security boundary. If something is reachable from the public internet, prove the boundary with a real request from outside the allow-list - a security control you haven't tried to defeat yourself isn't verified yet.
