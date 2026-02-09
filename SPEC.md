Create a scalar function that scores the presentation quality of a YC founder introduction video.

Input schema:
- type: object with a single 'video' field of type video
- The video field contains a founder introduction video

This is a scalar function that returns a score from 0 to 1.

Evaluate the founder video across these dimensions:
1. Energy and Conviction - genuine enthusiasm, sustained energy, voice modulation, body language, deep belief in the problem
2. Communication Clarity - ability to explain to outsiders, concrete examples, logical flow, avoidance of jargon
3. Team Chemistry (for multi-founder teams) - complementary styles, natural handoffs, balanced participation, genuine rapport
4. Authenticity - natural speech patterns, emotional congruence, specific personal anecdotes, comfort with uncertainty

The function should have 4 tasks, one for each dimension. Each task should use a vector.completion with binary HIGH/LOW responses and return the probability of HIGH.

IMPORTANT: Use simple input expressions like {"$jmespath": "input.video"} to pass the video to tasks.