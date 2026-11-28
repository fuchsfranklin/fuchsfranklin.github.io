---
title: "Multi-Agentic Oncology Value Scorecard Creation with LLMs"
excerpt: "Based on some great discussions with my previous Pfizer colleagues [Brett South](https://www.linkedin.com/in/brett-south-phd-famia-50242349), [Ajit Jadhav](https://www.linkedin.com/in/ajitjadhavusa), [Jay Ronquillo](https://www.linkedin.com/in/geronimoronquillo), [Jon Mauer](https://www.linkedin.com/in/jonathan-mauer), and [Stephen Watt](https://scholar.google.com/citations?user=LXkHB_8AAAAJ&hl=en), this project tests whether large language models (LLMs) can reproduce established, human-built oncology value frameworks such as the ISPOR Scorecard and the ASCO Value Framework. I compare three LLM approaches (a multi-agent system, a single-LLM pipeline, and retrieval-augmented generation) on data from ClinicalTrials.gov, PubMed, and OpenFDA, and check their output against the published reference values in Langdon et al. (2016). Later on I added a fourth, MOA-based multi-agent version to improve the synthesis step and make it easier to trace where each number in the final scorecard came from."
collection: portfolio
project_year: 2025
---
<br />
[<i class="fa fa-fw fa-code" aria-hidden="true"></i>](https://github.com/fuchsfranklin/multi-agentic-scorecard-creation) GitHub Code Repository

## Project Overview

Based on some great discussions with my previous Pfizer colleagues [Brett South](https://www.linkedin.com/in/brett-south-phd-famia-50242349), [Ajit Jadhav](https://www.linkedin.com/in/ajit-jadhav-pfizer), [Jay Ronquillo](https://www.linkedin.com/in/geronimoronquillo), [Jon Mauer](https://www.linkedin.com/in/jonathan-mauer), and [Stephen Watt](https://scholar.google.com/citations?user=LXkHB_8AAAAJ&hl=en), this project tests whether large language models (LLMs) can reproduce established, human-built oncology value frameworks such as the ISPOR Scorecard and the ASCO Value Framework. I compare three LLM approaches (a multi-agent system, a single-LLM pipeline, and retrieval-augmented generation) on data from ClinicalTrials.gov, PubMed, and OpenFDA, and check their output against the published reference values in Langdon et al. (2016). Later on I added a fourth, MOA-based multi-agent version to improve the synthesis step and make it easier to trace where each number in the final scorecard came from.
