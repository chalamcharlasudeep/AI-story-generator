<div align="center"><a name="readme-top"></a>


# 🎭 Interactive Story Generator<br/><h3>AI-Powered Collaborative Storytelling Platform</h3>

An innovative storytelling platform that leverages cutting-edge AI technology to create engaging, interactive narratives.<br/>
Supports multiple story genres, dynamic character creation, and real-time collaborative storytelling.<br/>



<sup> Revolutionizing creative storytelling through AI collaboration. Built for writers, creators, and storytelling enthusiasts.</sup>

</div>

> [!IMPORTANT]
> This project demonstrates modern AI-powered storytelling with real-time generation, multiple genre support, and collaborative narrative development. It combines Gradio's intuitive interface with Hugging Face's powerful language models to provide an engaging storytelling experience.



## ✨ Key Features

### `1` AI-Powered Story Generation

Experience next-generation storytelling with our advanced AI system powered by Hugging Face's Zephyr-7B-Beta model. The platform delivers coherent, engaging narratives that adapt to your creative input and maintain story continuity across multiple interactions.

Key capabilities include:
- 🤖 **Advanced AI Model**: Powered by HuggingFace Zephyr-7B-Beta
- 🔄 **Real-time Generation**: Streaming story development
- 🧠 **Context Awareness**: Maintains story coherence and character consistency
- 🎯 **Adaptive Storytelling**: Responds intelligently to user input

### `2` Multi-Genre Support

Choose from diverse story genres and themes to match your creative vision. Our platform supports comprehensive customization options for different storytelling styles.

**Available Genres:**
- 🏰 **Fantasy**: Magical worlds and mythical creatures
- 🚀 **Science Fiction**: Futuristic technology and space exploration
- 🔍 **Mystery**: Puzzles, investigations, and suspenseful plots
- 🗡️ **Adventure**: Thrilling journeys and heroic quests
- 💕 **Romance**: Emotional connections and relationship dynamics
- 👻 **Horror**: Supernatural elements and thrilling suspense

**Story Themes:**
- Adventure, Mystery, Romance, Historical, Slice of Life, Fairy Tale

### `3` Dynamic Character Creation

Build compelling characters using expert-designed templates or create custom personalities from scratch. Our character system helps develop rich personalities that drive your story forward.

**Character Templates:**
- 🗡️ **Adventurer**: Brave explorers who love challenges
- 🔍 **Detective**: Keen investigators with sharp observation skills
- 🎨 **Artist**: Creative individuals with unique perspectives
- 🔬 **Scientist**: Curious researchers dedicated to discovery
- 👤 **Ordinary Person**: Relatable characters with rich inner worlds

### `*` Additional Features

Beyond core storytelling, the platform includes:

- [x] 🎛️ **Advanced Controls**: Fine-tune creativity, coherence, and length
- [x] 💾 **Story Management**: Save and export your creative works
- [x] 🔄 **Real-time Interaction**: Continuous dialogue with AI
- [x] 📊 **Parameter Control**: Adjust temperature, max tokens, and sampling
- [x] 🎨 **Intuitive Interface**: User-friendly Gradio-based design
- [x] 📱 **Responsive Design**: Works seamlessly across devices
- [x] 🔧 **Customizable Settings**: Tailor the experience to your preferences
- [x] 📖 **Built-in Guidance**: Comprehensive usage instructions

> ✨ More features are continuously being added based on community feedback.

<div align="right">

[![][back-to-top]](#readme-top)

</div>

## 🛠️ Tech Stack

    

**Core Technologies:**
- **Language**: Python 3.8+ for robust backend processing
- **Interface**: Gradio 4.44.1 for intuitive web interface
- **AI Engine**: Hugging Face Hub 0.25.2 for model access
- **Deep Learning**: PyTorch 2.2.1 for neural network operations
- **NLP**: Transformers 4.38.2 for advanced language processing


## 🏗️ Architecture

### System Architecture

```mermaid
graph TB
    subgraph "User Interface"
        A[Gradio Web Interface] --> B[Story Controls]
        B --> C[Character Settings]
        C --> D[Parameter Controls]
    end
    
    subgraph "Core Engine"
        E[Story Generator] --> F[AI Model Client]
        F --> G[Context Manager]
        G --> H[Response Processor]
    end
    
    subgraph "AI Services"
        I[HuggingFace Hub]
        J[Zephyr-7B-Beta Model]
        K[Streaming API]
    end
    
    subgraph "Storage"
        L[Story Files]
        M[User Sessions]
        N[Configuration]
    end
    
    A --> E
    F --> I
    I --> J
    J --> K
    E --> L
    A --> M
    D --> N
```

### Data Flow

```mermaid
sequenceDiagram
    participant U as User
    participant G as Gradio Interface
    participant S as Story Generator
    participant H as HuggingFace API
    participant M as AI Model
    
    U->>G: Input Story Parameters
    G->>S: Process Story Request
    S->>H: Send Prompt to API
    H->>M: Forward to Zephyr Model
    M->>H: Stream Response
    H->>S: Return Generated Text
    S->>G: Update Story Display
    G->>U: Show Real-time Story
```

## 🚀 Getting Started

### Prerequisites

> [!IMPORTANT]
> Ensure you have the following installed:

- Python 3.8 or higher ([Download](https://python.org/downloads/))
- pip package manager
- Git ([Download](https://git-scm.com/))
- Hugging Face account and API token ([Get Token](https://huggingface.co/settings/tokens))

### Quick Installation

**1. Clone Repository**

```bash
git clone https://github.com/ChanMeng666/interactive-story-generator.git
cd interactive-story-generator
```

**2. Install Dependencies**

```bash
# Install required packages
pip install -r requirements.txt
```

**3. Environment Setup**

```bash
# Create environment file
touch .env

# Add your Hugging Face token
echo "HF_TOKEN=your_hugging_face_token_here" >> .env
```

**4. Run Application**

```bash
python app.py
```

🎉 **Success!** Open [http://localhost:7860](http://localhost:7860) to start creating stories.



### Basic Usage

**Getting Started:**

1. **Choose Story Style** - Select from Fantasy, Sci-Fi, Mystery, Adventure, Romance, or Horror
2. **Pick Theme** - Choose Adventure, Mystery, Romance, Historical, Slice of Life, or Fairy Tale
3. **Create Character** - Use templates or custom descriptions
4. **Describe Scene** - Set the initial story environment
5. **Generate Story** - Click "✨ Start Story" to begin
6. **Continue Narrative** - Interact with AI to develop the plot

**Story Generation Process:**

```python
# Example story generation flow
story_params = {
    "style": "Fantasy",
    "theme": "Adventure", 
    "character": "A brave knight seeking ancient treasures",
    "scene": "A mysterious forest at dawn"
}

# AI generates opening based on parameters
# User provides input to continue story
# AI maintains context and continues narrative
```

## 🎨 Story Customization

**Character Templates:**

```python
CHARACTER_TEMPLATES = {
    "Adventurer": "A brave and fearless explorer who loves adventure and challenges.",
    "Detective": "A keen and observant detective skilled in observation and deduction.",
    "Artist": "A creative artist with unique perspectives on beauty.",
    "Scientist": "A curious scientist dedicated to exploring the unknown.",
    "Ordinary Person": "An ordinary person with a rich inner world."
}
```

**Story Styles & Themes:**

- **Fantasy**: Magical realms, mythical creatures, epic quests
- **Science Fiction**: Future technology, space exploration, AI
- **Mystery**: Puzzles, investigations, hidden secrets
- **Adventure**: Thrilling journeys, heroic challenges
- **Romance**: Emotional connections, relationship dynamics
- **Horror**: Supernatural elements, suspenseful atmosphere

## ⌨️ Development

**Setup Development Environment:**

```bash
# Clone repository
git clone 
cd interactive-story-generator

# Install development dependencies
pip install -r requirements.txt

# Run in development mode
python app.py
```

**Development Scripts:**

```bash
# Start development server
python app.py

# Run with debug mode
DEBUG_MODE=true python app.py

# Test story generation
python -c "from app import generate_story; print(list(generate_story('test scene', 'Fantasy', 'Adventure', 'test character')))"
```

**Project Structure:**

```
interactive-story-generator/
├── app.py                    # Main application file
├── requirements.txt          # Python dependencies
├── .env                     # Environment variables
├── stories/                 # Generated story files
├── public/                  # Static assets
│   └── interactive-story-generator-logo.svg
├── README.md               # Project documentation
├── LICENSE                 # Apache 2.0 License
└── CODE_OF_CONDUCT.md     # Community guidelines
```
