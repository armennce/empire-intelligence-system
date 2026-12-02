# Star Wars Holocron — Scene Classifier & Lore Census 🌌

> **Status:** Concept pivot & work in progress *(Migrating from a pure SQL census schema to a Python + Computer Vision pipeline)*

## Overview
Originally started as a relational database exercise to catalog Star Wars planets and factions, this project is evolving into a fun **image-analysis and metadata-tagging sandbox**. 

The goal is to feed film stills into a Python script that automatically identifies the **planet**, the **factions present**, and a few **completely unnecessary but fun metrics** (e.g., biome type, chaos level, or trooper density), before logging everything into a SQL database for querying.

## Planned Pipeline
1. **Image Ingestion:** Load movie frames / screenshots from a local folder.
2. **Zero-Shot Visual Classification (Python):**
   - Use **CLIP** (`transformers` / `open-clip`) to match visual features against candidate prompts for planets (*Tatooine, Hoth, Endor, Coruscant, Mustafar...*) and factions (*Galactic Empire, Rebel Alliance, Galactic Republic, CIS...*).
   - Extract fun extra attributes (dominant color palette, environment/weather tags, "likelihood of a bad feeling about this").
3. **Lore Census Storage (SQL / SQLite):**
   - Store predictions, confidence scores, and frame metadata in a normalized SQL database.
   - Run analytical queries across movies, factions, and environments.

## Tech Stack
- **Language:** Python
- **Vision / AI:** `transformers` (CLIP), `Pillow` / `OpenCV`
- **Database:** `sqlite3` / SQL

## Current Roadmap
- [x] Initial SQL schema design (planets, factions, affiliations)
- [ ] Set up zero-shot CLIP classification script on sample film stills
- [ ] Connect classifier outputs to SQLite ingestion pipeline
- [ ] Add fun custom tags & summary stats queries
