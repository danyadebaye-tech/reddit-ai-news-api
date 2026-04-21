# Reddit AI News API

A lightweight API that aggregates and structures trending AI, technology, and science-related discussions from Reddit.

## 🚀 Overview

This project collects high-quality posts from selected subreddits and transforms them into structured, easy-to-consume data.

The goal is to provide a clean and minimal API for developers, researchers, and enthusiasts who want to stay updated on trending AI and tech discussions.

## 📊 Features

- Fetches posts using the official Reddit API (no scraping)
- Filters content by relevance (AI, tech, science)
- Removes duplicates and low-quality posts
- Generates structured JSON output
- Designed for external API access

## 📡 Example Output

```json
{
  "title": "New AI Model Breakthrough",
  "subreddit": "r/artificialIntelligence",
  "url": "https://reddit.com/...",
  "summary": "Users discuss a new open-source AI model outperforming previous benchmarks.",
  "tags": ["AI", "machine learning"]
}
