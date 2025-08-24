# Tweet Template System

A reusable prompt template system for generating social media content using LLM APIs. This system demonstrates clean separation of template logic from API calls with comprehensive validation.

## Features

- ✅ Reusable template system with variable interpolation
- ✅ Input validation for tweet parameters
- ✅ Multiple tone options (professional, humorous, casual, excited, informative, sarcastic)
- ✅ Configurable word limits (5-50 words)
- ✅ Clean separation of concerns
- ✅ Comprehensive error handling

## Setup

1. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

2. **Configure API key:**
   ```bash
   cp .env.example .env
   # Edit .env and add your Gemini API key
   ```

## Usage

### Basic Tweet Generation

```python
from prompt_template import TweetTemplate
from main import generate_tweet

# Generate a professional tweet about AI
tweet = generate_tweet(
    topic="Artificial Intelligence",
    tone="professional", 
    max_words=25
)
print(tweet)
```

### Template System API

#### TweetTemplate Class

```python
from prompt_template import TweetTemplate

template = TweetTemplate()

# Generate prompt (without API call)
prompt = template.generate_tweet_prompt(
    topic="Python Programming",
    tone="humorous",
    max_words=20
)

# Direct template formatting
formatted = template.format(
    topic="Machine Learning",
    tone="excited",
    max_words=15
)
```

#### Available Tones
- `professional` - Business-appropriate, formal tone
- `humorous` - Funny, entertaining content
- `casual` - Relaxed, conversational style
- `excited` - Enthusiastic, energetic tone
- `informative` - Educational, fact-focused
- `sarcastic` - Witty, ironic commentary

#### Parameters
- **topic** (str): Main subject (min 2 characters)
- **tone** (str): Writing style (from available tones)
- **max_words** (int): Word limit (5-50 words)

## Demo Examples

Run the demo script to see three different tweet styles:

```bash
python main.py
```

### Sample Outputs

**Example 1: Professional AI Tweet**
```
Topic: Artificial Intelligence
Tone: professional
Max Words: 25

Generated Tweet:
Artificial Intelligence is transforming industries by automating complex tasks, enhancing decision-making, and creating innovative solutions for tomorrow's challenges.
```

**Example 2: Humorous Coffee Tweet**
```
Topic: Coffee
Tone: humorous
Max Words: 20

Generated Tweet:
Coffee: because adulting is hard and sleep is apparently optional. Powered by caffeine, fueled by desperation.
```

**Example 3: Casual Remote Work Tweet**
```
Topic: Remote Work
Tone: casual
Max Words: 30

Generated Tweet:
Remote work life: pajama pants, endless video calls, and discovering your cat is the most productive team member. Living the dream!
```

## Template Validation

The system includes comprehensive validation:

```python
# ❌ Invalid tone
generate_tweet("Python", "angry", 20)  # ValueError

# ❌ Invalid word count
generate_tweet("Python", "professional", 100)  # ValueError

# ❌ Empty topic
generate_tweet("", "professional", 20)  # ValueError
```

## Creating Custom Templates

```python
from prompt_template import create_custom_template

# Create a custom blog post template
blog_template = create_custom_template(
    template="Write a {length} blog post about {topic} in a {style} tone.",
    required_vars=["topic", "length", "style"]
)

prompt = blog_template.format(
    topic="Python web development",
    length="short",
    style="beginner-friendly"
)
```

## Project Structure

```
d:\Downloads\ASSIGN\
├── main.py              # Demo script with 3 examples
├── prompt_template.py   # Template system implementation
├── .env.example         # Environment variables template
├── .gitignore          # Git ignore rules
├── requirements.txt    # Python dependencies
└── README.md           # This file
```

## Error Handling

- **API Errors**: Detailed error messages for API failures
- **Validation Errors**: Clear feedback for invalid parameters
- **Network Errors**: Timeout and connection error handling
- **Template Errors**: Missing variable detection

## Security

- ✅ API keys stored in environment variables
- ✅ `.env` file excluded from version control
- ✅ No hardcoded secrets in source code
- ✅ Input validation prevents injection attacks
