# Card Data

This directory contains the card content in JSON format.

## Files

- `prompt_cards.json` - Cards that set up scenarios with blanks to fill
- `response_cards.json` - Cards that fill in the blanks

## Structure

### Prompt Cards

```json
{
  "id": "p001",              // Unique identifier
  "text": "Text with ____",   // Card text (blanks marked with ____)
  "blanks": 1,               // Number of blanks (1, 2, or 3)
  "category": "work",        // Thematic category
  "tags": ["jobs", "future"] // Searchable tags
}
```

### Response Cards

```json
{
  "id": "r001",              // Unique identifier
  "text": "card text",        // Response text (noun phrase)
  "category": "tech",        // Thematic category
  "tags": ["ai", "jobs"]     // Searchable tags
}
```

## Categories

### Prompt Card Categories
- `work` - Jobs, employment, labor
- `science` - Research, discoveries, technology
- `events` - News, crises, milestones
- `daily-life` - Everyday experiences
- `society` - Social structures, governance

### Response Card Categories
- `emerging-tech` - New technologies
- `social-change` - Societal shifts
- `everyday-life` - Daily life items
- `challenges` - Problems and crises

## Adding New Cards

When adding cards, remember:
- Response cards should be noun phrases (to fit grammatically)
- Prompts should be concise (1-2 sentences max)
- Use tags to enable filtering and analysis
- IDs should be sequential within type (p001, p002... / r001, r002...)
