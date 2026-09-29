# SAMVEDNA

## AI-Powered Dynamic Mental Health Monitoring and Distress Prediction System

SAMVEDNA is an AI-powered platform designed to continuously monitor the psychological distress of victims and identify changes in their emotional state over time.

The system combines periodic low-burden check-ins, text-based emotion analysis, case information, and risk monitoring to help authorized officers and counsellors understand when human intervention may be required.

## Key Features

- Dynamic distress monitoring
- AI-based emotion analysis
- Risk-level and trend monitoring
- Low-burden periodic check-ins
- CCTNS case-data integration
- Officer and counsellor dashboards
- Consent-based human escalation
- PostgreSQL-based case and monitoring data
- Python-based AI service using NLP and emotion classification

## System Workflow

CCTNS Case Registration
        ↓
CCTNS Mock Backend
        ↓
SAMVEDNA Backend
        ↓
PostgreSQL
        ↓
Periodic Monitoring
        ↓
AI Emotion / Distress Analysis
        ↓
Risk Monitoring
        ↓
Authorized Officer / Counsellor
        ↓
Human Intervention

## Technology Stack

### Frontend
- React
- TypeScript
- Vite
- CSS / Tailwind CSS

### Backend
- Node.js
- Express.js
- REST APIs

### Database
- PostgreSQL for SAMVEDNA
- MySQL for CCTNS mock system

### AI / NLP
- Python
- FastAPI
- Hugging Face Transformers
- PyTorch
- Emotion classification model

## AI Module

The AI service analyzes text submitted through the monitoring system and identifies the most probable emotional state along with its confidence score.

The current prototype uses:

`j-hartmann/emotion-english-distilroberta-base`

The AI service is implemented as a separate FastAPI service.

## CCTNS Integration

The prototype demonstrates a workflow where registered case information from the CCTNS mock system can be fetched by SAMVEDNA.

CCTNS uses MySQL, while SAMVEDNA uses PostgreSQL.

Case information is transferred through REST APIs.

## User Roles

- District Officer
- Counsellor
- State Administrator
- National Administrator

Each role can access information relevant to its responsibilities.

## Purpose

SAMVEDNA focuses on identifying distress and supporting timely human intervention. It is not intended to determine legal case priority or replace professional counselling.

## Project

**Team:** TechTrack

**SIH Problem Statement:** 26094

**Project Name:** SAMVEDNA