


# SignLookup: Memory-Motion to ASL Word Retrieval with 3D Mesh Generation


🧠 Motivation

ASL learners often face a common challenge:

“I remember how the sign moves, but I don’t remember what it means.”

Traditional dictionaries rely on:
	•	Alphabetical order
	•	Topic categories
	•	Text search

But none of these are effective when the learner only remembers the motion.

SignLookup fills this gap by providing a motion-centric lookup system—a reverse dictionary for ASL based on movement rather than text.


🔍 Overview

Learning American Sign Language (ASL) can be challenging for beginners, especially when they remember the motion of a sign but forget the ASL word it represents. Currently, there is no effective tool that helps learners resolve this mismatch.

SignLookup addresses this problem by providing a motion-based retrieval framework that allows users to recall ASL vocabulary through remembered movements.

⸻

✨ Key Features

1. Motion-to-Description Generation

Given a user-described or user-recorded hand motion, SignLookup automatically generates a natural-language description of the sign’s parameters:
	•	Handshape
	•	Palm orientation
	•	Location
	•	Movement
	•	Non-manual signals

2. ASL Word Inference

The RAG system infers probable ASL word candidates that match the generated motion description, helping learners recall vocabulary they partially remember.

3. 3D Motion Generation and Visualization

To ensure clarity and correctness, SignLookup generates and renders a 3D SMPL-X motion preview, allowing users to visually confirm whether the inferred sign matches their memory.

⸻

