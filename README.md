# Founder Video Quality Scorer

A scalar function that evaluates the presentation quality of Y Combinator founder introduction videos. Returns a score from 0 to 1, where 0 indicates poor presentation quality and 1 indicates exceptional presentation quality.

## Overview

This function assesses founder videos across four key dimensions that matter for startup success:

1. **Energy and Conviction** - Does the founder demonstrate genuine enthusiasm and deep belief in the problem they're solving?
2. **Communication Clarity** - Can the founder explain their company and vision in a way that outsiders can understand?
3. **Team Chemistry** - How well do multiple founders work together, or how does a solo founder approach teamwork?
4. **Authenticity** - Does the founder come across as genuine rather than performed?

## Input

The function accepts a single video input:

```json
{
  "video": {
    "type": "video_url",
    "video_url": {
      "url": "https://example.com/founder-introduction.mp4"
    }
  }
}
```

## Output

Returns a scalar score between 0 and 1, aggregated from the four dimensional scores. Higher scores indicate better presentation quality across all dimensions.

## Evaluation Dimensions

### Energy and Conviction
- Genuine enthusiasm with natural voice variation and emphasis
- Sustained energy throughout the video
- Open body language with natural gestures
- Deep belief in the problem being solved
- Eye contact and urgency in delivery

### Communication Clarity
- Accessibility to outsiders without industry background
- Concrete examples instead of abstract descriptions
- Logical flow from problem to solution
- Avoidance of jargon and acronyms
- Economy of words with appropriate pacing

### Team Chemistry
For multi-founder teams:
- Complementary styles and perspectives
- Natural handoffs and building on each other's points
- Balanced participation
- Genuine rapport and mutual support

For solo founders:
- Approach to building and working with teams
- Openness to collaboration and input

### Authenticity
- Natural speech patterns (not scripted)
- Emotional congruence (what is said matches how it's said)
- Specific personal anecdotes
- Comfort with uncertainty
- Unique voice and personality

## Use Cases

- **YC Application Evaluation**: Quickly assess founder video quality at scale
- **Founder Coaching**: Identify specific areas for presentation improvement
- **Interview Preparation**: Understand strengths and weaknesses before live pitches
- **Research**: Study what presentation qualities correlate with startup success

## Notes

This function evaluates presentation quality, not founder quality or startup potential. It should be used as one input among many in a holistic evaluation process. Be aware of potential cultural, neurodiversity, and language biases in video presentation assessment.
