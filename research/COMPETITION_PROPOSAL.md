# EDUX – Misconception Radar: An Offline AI Learning Intelligence System

## Idea summary

EDUX is an offline-first AI learning-support system designed to identify possible conceptual misunderstandings and prerequisite knowledge gaps from a student's written work and spoken explanation. Rather than simply marking an answer correct or incorrect, it aims to understand the reasoning behind the answer and provide focused support.

## Problem statement

Many students learn by memorizing steps without fully understanding the underlying concepts. Conventional assessments commonly emphasize marks and right/wrong answers. Teachers may not have enough time to inspect every student's reasoning and identify the exact concepts that need to be retaught. This can allow misconceptions to remain unnoticed and affect later learning.

## Proposed solution

A student uses a mobile phone to scan handwritten work, diagrams, or a textbook question and optionally explains their reasoning by voice in Tamil or English. EDUX analyses the available evidence to suggest likely misconceptions and missing prerequisite concepts. It then recommends personalized micro-lessons, visual explanations, and practice challenges.

A teacher-facing dashboard summarizes learning gaps across the class. It is designed to show aggregated trends, such as confusion between voltage, current, resistance, and power, rather than merely displaying marks.

## Core features

1. **Misconception Radar:** Analyses written responses and spoken reasoning to identify possible conceptual misunderstandings.
2. **Knowledge DNA:** Represents a learner's concept progress and prerequisite relationships.
3. **Teach Me Back:** Invites a student to explain a concept in their own words or voice.
4. **Personalized micro-learning:** Recommends short explanations, visuals, and practice based on the identified gap.
5. **Offline Classroom Brain:** Uses downloaded content and local Wi-Fi synchronization to support classrooms with limited internet access.
6. **Teacher insight dashboard:** Presents aggregated class-level misconception patterns to guide lesson planning.

## Example scenario

A class of 40 students completes a lesson on basic electrical concepts. EDUX's proposed dashboard could summarize how many responses indicate confusion among voltage, current, resistance, and power. The teacher can use this information to revisit the concepts that need attention.

## Intended users and impact

- **Students:** Receive focused explanations and practice based on their learning needs.
- **Teachers:** Gain a clearer view of class-level conceptual gaps.
- **Schools with limited connectivity:** Can use downloaded content and local-network synchronization.

The intended impact is improved conceptual understanding, more targeted teaching, and better access to learning support in low-connectivity environments.

## Feasibility and prototype scope

The first prototype will focus on one subject area and a small set of concepts. It will use a teacher-reviewed misconception library, basic image/text capture, optional voice input, a limited concept map, and a simple teacher dashboard. Offline storage and local Wi-Fi synchronization will be developed as core design requirements.

AI-generated interpretations will be presented as suggestions, not definitive judgments. Student privacy and teacher oversight will be considered throughout development.

## Current status and validation

This document describes a project concept. The proposed capabilities have not yet been demonstrated or validated. Prototype testing with students and teachers will be needed to measure identification accuracy, usability, learning improvement, and offline reliability.
