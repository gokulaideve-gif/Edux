# Proposed System Architecture

This is a conceptual architecture for the first EDUX prototype. It is not a description of an already implemented system.

## Student application

- Capture handwritten answers, diagrams, or textbook questions.
- Record an optional spoken explanation.
- Display suggested misconception feedback.
- Deliver downloaded micro-lessons and practice activities.
- Store learning activity locally when offline.

## Learning analysis layer

- Extract relevant text or symbols from captured work.
- Process the student's explanation when voice input is enabled.
- Compare evidence with a teacher-reviewed misconception library.
- Map concepts to prerequisite relationships.
- Return likely gaps with an uncertainty-aware explanation.

## Content and recommendation layer

- Maintain short lessons, visual explanations, and practice questions.
- Map each activity to a concept and its prerequisites.
- Recommend the next learning activity based on the suggested gap.

## Teacher dashboard

- Show aggregated classroom trends.
- Highlight concepts that may need reteaching.
- Avoid exposing unnecessary personal student information.
- Allow teacher review and correction of automated interpretations.

## Offline and synchronization layer

- Keep essential content and recent learning records on the device.
- Synchronize between student and teacher devices over a local Wi-Fi network when available.
- Queue updates until a connection is available.
- Define conflict handling and privacy protections before implementation.

## High-level data flow

1. Student captures work and optionally records an explanation.
2. The app processes the evidence locally where feasible.
3. The analysis layer compares it with the selected concept and misconception patterns.
4. EDUX presents a suggested learning gap and targeted activities.
5. The student's progress is stored locally.
6. Aggregated classroom insights are synchronized to the teacher dashboard.

## Prototype constraints

Start with one subject, a small concept graph, and a curated misconception set. Evaluate image/voice input quality, inference reliability, battery and device requirements, privacy, and offline synchronization before expanding.
