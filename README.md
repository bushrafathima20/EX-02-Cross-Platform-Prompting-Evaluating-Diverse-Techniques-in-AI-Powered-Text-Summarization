# EX-02-Cross-Platform-Prompting-Evaluating-Diverse-Techniques-in-AI-Powered-Text-Summarization

## AIM
To evaluate and compare the effectiveness of prompting techniques (zero-shot, few-shot, chain-of-thought, role-based) across different AI platforms (e.g., ChatGPT, Gemini, Claude, Copilot) in a specific task: text summarization.

## Scenario:
You are part of a content curation team for an educational platform that delivers quick summaries of research papers to undergraduate students. Your task is to summarize a 500-word technical article on "The Basics of Blockchain Technology" using multiple AI platforms and prompting strategies.

Your goal is to determine which combination of prompting technique + platform provides the best summary in terms of:

Accuracy

Coherence

Simplicity

Speed

User experience

## Algorithm
## Step 1: 
Define the objective of summarizing the 500-word article on “The Basics of Blockchain Technology” for undergraduate students.

## Step 2: 
Select AI platforms such as ChatGPT, Google Gemini, and Claude for comparison.

## Step 3: 
Prepare three prompts using zero-shot, few-shot, and structured prompting techniques.

## Step 4: 
Submit the same article and prompts to each AI platform and collect the generated summaries.

## Step 5: 
Evaluate each summary based on accuracy, coherence, simplicity, speed, and user experience.

## Step 6: 
Assign scores from 1 to 5 for each evaluation criterion and compare the results.

## Step 7: 
Identify the best combination of AI platform and prompting technique based on the overall scores.

## Step 8: 
Present the results in a comparison table and select the most suitable approach for educational content summarization.

## Output
# ChatGPT:
Recommended Vacation Packages: • Beachfront resort in Bali with a diving certification course. • Maldives all-inclusive resort with snorkeling and private tours. • Costa Rica eco-lodge with underwater excursions and yoga.

# Claude:
Personalized Travel Suggestions: • Diving package in the Bahamas, complete with resort and activity booking. • Private Maldives villa with a guided snorkeling tour and beach access. • Bali wellness package that includes diving and local cultural experiences.

# Evaluation:
![image](https://github.com/user-attachments/assets/55327465-b176-4823-933a-1e42f4129479)

Winner: Tie – Both platforms interpreted the tabular input effectively.

# 3. Missing Word Prompting
# Prompt:
```
"User is interested in [tropical destinations] and [beach resorts]. Suggest vacation packages like _______."
```
# Outputs:
# ChatGPT:
You might enjoy an all-inclusive stay in the Maldives, complete with guided snorkeling tours, or a luxury resort in Hawaii with surfing lessons and oceanfront villas.

# Claude:
Explore trips to the Caribbean with private beach villas and optional water sport packages, or perhaps a retreat in the Seychelles featuring beach activities and local cultural experiences.

# Evaluation:
![image](https://github.com/user-attachments/assets/979ab7be-3bdc-44e1-af9b-40c822bdc37d)
Winner: Claude – Slightly more creative with diverse vacation options.

# Result:
Thus, the summarized Result section based on the experiment using the three prompt types (Straightforward, Tabular Format, Missing Word) and two AI platforms (ChatGPT and Claude).


