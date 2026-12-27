# Nguyễn Đôn Đức · Edward Nguyen

**Python Developer | AI Automation, RAG & Data Engineering**

I turn recurring spreadsheet work into reusable Python scripts and build search tools that show which documents support an answer. I’m a research assistant at VinUniversity’s Center for AI Research and an MSc Computer Science student there.

[Portfolio](https://edward1503.github.io/portfolio/) · [LinkedIn](https://www.linkedin.com/in/edward1503/) · [Hugging Face](https://huggingface.co/edward1503) · Ho Chi Minh City, Vietnam (UTC+7)

## Selected work

| Project | What I worked on |
| --- | --- |
| [Document search across 5.23M documents](https://github.com/edward1503/vdt-meeting-search) | I tested whether a search engine could find **all** the pages needed for a multi-step question. [See the benchmark below](#how-i-evaluate-search). |
| [VLearn · AI tutoring](https://github.com/edward1503/vlearn-adaptive) | As full-stack and DevOps lead, I worked on learner and admin interfaces, authentication, deployment and monitoring. Our team’s platform was used in the AI20K training program. |
| [AWS air quality pipeline](https://github.com/edward1503/Data-Science-AI-Engineering-Personal-Projects/tree/main/AWS%20Data%20Pipeline) | I combined CSV files and live readings. Checks for missing, stale or out-of-range data stop a bad batch before it reaches city reports. |
| [Cyclistic · bike-share analysis](https://github.com/edward1503/Cyclistic-Bike-Share-Data-Analysis) | I cleaned trip records and compared casual riders with members to identify when a membership campaign could reach leisure riders. |
| [Explainable credit risk](https://github.com/edward1503/xAI-credit-risk) | Our team used SHAP and LIME to explore which features influenced credit risk predictions. |
| [Portfolio website](https://github.com/edward1503/portfolio) | I built a Next.js site where readers can inspect the interfaces, architecture and results behind these projects. |

## How I evaluate search

A relevant page can still leave half a question unanswered. On **7,405 HotpotQA test questions**, I measured how often the top ten results included every supporting document. Expanding the search with titles and entities improved coverage by **8.33 percentage points**. The trade-off was slower retrieval, with p95 latency rising from 0.76 to 1.60 seconds.

[![Full-support Recall at 10 rose from 51.75% to 60.08% on HotpotQA](https://raw.githubusercontent.com/edward1503/portfolio/6e9fcee33fa1fcf5e056756f055c331a0bf817c0/public/projects/retrieval-benchmark.png)](https://github.com/edward1503/vdt-meeting-search/tree/main/evaluation/results/hotpotqa_full/test_full)

## Working together

I take on part-time projects in Python automation, data cleanup, FastAPI integrations and document search. For a first conversation, [message me on LinkedIn](https://www.linkedin.com/in/edward1503/) with an example of the input, the output you need and how you’ll check it. Please leave out credentials and private data.

<details>
<summary>Research and technical background</summary>

- **Research** · First author of a [Springer paper on financial time series forecasting](https://doi.org/10.1007/978-3-032-03751-0_8).
- **Data and infrastructure** · Python, SQL, PostgreSQL, AWS Glue, Athena, Docker and GitHub Actions.
- **Search and applications** · Elasticsearch, LangGraph, PyTorch, FastAPI, Redis and React.

</details>

<details>
<summary>GitHub contributions</summary>

![Contribution graph](https://raw.githubusercontent.com/edward1503/edward1503/output/github-contribution-grid-snake.svg)

</details>
