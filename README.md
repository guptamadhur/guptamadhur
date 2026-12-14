# Madhur Gupta

**Associate VP at JPMorgan Chase · Applied AI & full-stack engineering · Bengaluru, India**

I build software that helps people find information and make decisions. I have 8+ years of experience building search, forecasting and recommendation systems across banking, travel and local services.

[AI/ML portfolio](https://madhurgupta.web.app/portfolio) · [Résumé](https://madhurgupta.web.app/resume) · [LinkedIn](https://www.linkedin.com/in/madhur-gupta/) · [Email](mailto:guptamadhur96@gmail.com)

## Featured project

### [Semantic Spotter](https://github.com/guptamadhur/Semantic-Spotter) · Retrieval-augmented generation

**Which passages in an insurance policy support an answer to a coverage question?** I built a notebook that searches seven policy PDFs and gives a language model the most relevant passages as context.

- **Index** — Split policy pages into overlapping chunks, cache their embeddings and store them in FAISS.
- **Retrieve** — Select a diverse set of candidate passages, then rerank them with a Hugging Face cross-encoder.
- **Check** — Run example questions and compare the answers with the source policies to spot missing context.

[Explore the notebook and validation questions](https://github.com/guptamadhur/Semantic-Spotter/blob/production/semantic-spotter-langchain-reference_Madhur_Gupta.ipynb)

## Machine learning & data analysis

| Project | What I explored | Methods |
| --- | --- | --- |
| [Skin lesion classification](https://github.com/guptamadhur/MelanomaDetectionAssignment) | How to train a classifier on nine unevenly represented categories of skin lesion images. This was an academic study, without clinical validation. | Convolutional neural networks, image augmentation, TensorFlow |
| [Bike-sharing demand](https://github.com/guptamadhur/Bike-Sharing-Assignment) | Which features help predict daily rentals, and how does regularisation affect the model? | Linear regression, Ridge, Lasso, recursive feature elimination |
| [Lending Club risk analysis](https://github.com/guptamadhur/LendingClubCaseStudy) | In a team case study, we examined how borrower and loan characteristics varied across repayment outcomes. | Exploratory data analysis, Python, pandas |

## Engineering experience

**JPMorgan Chase** · Promoted from Associate to Associate VP in November 2025

- Built forecasting models in Python and TensorFlow. Applied natural language processing to improve search relevance by 35% and reduce response time by 20%.
- Combined Splunk logs and Dynatrace data in an AI-assisted tool that helps engineers investigate production incidents.
- Built reusable Spring Boot libraries for database configuration across 18+ microservices, reducing deployment time by 40%.

**MakeMyTrip** · Promoted from Software Developer I to Senior Software Developer II in January 2022

- Built a travel personalisation engine that processed over one million interactions a day and helped increase conversion by 10%.
- Developed React components and an A/B testing framework to measure how product changes affected engagement.

## Collaboration

I’m interested in open-source work on retrieval quality, NLP and tools for evaluating AI applications. If you’re working on a related problem, [get in touch](mailto:guptamadhur96@gmail.com).
