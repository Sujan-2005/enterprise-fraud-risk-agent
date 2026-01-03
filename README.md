# enterprise-fraud-risk-agent
Enterprise Fraud Risk &amp; Insights Copilot is a multi-agent AI system that evaluates suspicious financial transactions using Intake, Rules, ML-Risk, and Explanation agents to deliver APPROVE, REVIEW, or BLOCK decisions.
# Enterprise Agent: Fraud Risk & Insights Copilot¶
This notebook implements an Enterprise Agent system for fraud risk analysis.

We use a multi-agent architecture with tools, sessions & memory:

Intake Agent – loads a fraud case and its transactions
Rules Agent – applies business rules for a rule-based risk score
ML Risk Agent – simulates an ML-based risk score
Explanation Agent – combines everything and produces a final decision
Abstract
This project presents an Enterprise Fraud Risk & Insights Copilot, a multi-agent AI system designed to assist financial compliance and fraud-risk analysts in rapidly evaluating suspicious transaction cases. The system uses a four-agent pipeline (Intake, Rules, ML-Risk, Explanation) and leverages custom tools, computation tools, persistent memory, and observability logs to simulate real-world investigative decision-making. Each agent performs a specialized task and communicates sequentially to deliver a final fraud-risk decision such as APPROVE, REVIEW, or BLOCK. This agent framework demonstrates applied concepts from the 5-Day AI Agents Intensive program, fulfilling multi-agent architecture, tool usage, session & memory management, and monitoring requirements.

Problem Statement
Financial institutions, payment gateways, and UPI-based platforms process millions of digital transactions daily, making it extremely difficult and time-consuming for human fraud-risk teams to evaluate suspicious activities manually. Delayed decisions can result in financial loss, chargebacks, and regulatory penalties, while false-positive blocking can hurt genuine customers and business reputation. Therefore, there is a need for a fast, explainable, AI-driven decision-support system to assist analysts in fraud review processes.
