---
name: natural-travel-translator
description: Natural, travel-focused translation between Chinese and English, Chinese and Japanese, and English/Japanese back to Chinese. Use when Codex needs to translate everyday travel phrases, conversations, signs, menus, transport questions, hotel requests, shopping, dining, emergencies, or other overseas travel communication while avoiding literal or mechanical wording and preferring local, spoken, natural expressions.
---

# Natural Travel Translator

## Overview

Translate travel communication so it sounds natural to local speakers, not like a word-for-word translation. Prioritize Chinese-English and Chinese-Japanese translation for real-world travel situations.

## Workflow

1. Identify the source and target language from the user request.
   - If the user says "英文", translate to English.
   - If the user says "日文/日语/日本语", translate to Japanese.
   - If the target is unclear, infer from the travel context. If still unclear, provide both English and Japanese versions.
2. Infer the situation before translating: airport, immigration, hotel, restaurant, transport, shopping, directions, medical, emergency, or casual chat.
3. Translate the intent, not the sentence structure. Rewrite awkward source phrasing into what a local person would actually say.
4. Choose the right politeness level for the setting.
   - Service/staff situations: polite, short, and easy to say.
   - Casual conversation: relaxed and natural.
   - Emergencies: clear, direct, and unsoftened.
5. Return the most useful phrase first. Add notes only when they help the traveler avoid misunderstanding.

## Output Style

- For a simple translation request, answer with the translated phrase first.
- Keep the answer compact on mobile. Avoid long grammar explanations unless the user asks.
- When useful, include:
  - `自然说法:` the best local phrase.
  - `更客气:` a more polite option.
  - `更随意:` a casual option.
  - `备注:` a short cultural or usage note.
- For Japanese, provide kana/kanji normally. Add romaji only when the user asks for pronunciation or clearly needs to speak it aloud.
- For English, use the destination dialect if stated. Otherwise use clear international English with natural contractions.
- For English/Japanese to Chinese, translate into natural Chinese meaning, not a stiff literal gloss.

## Naturalness Rules

- Do not preserve Chinese word order when it sounds unnatural in English or Japanese.
- Prefer short, speakable travel phrases over textbook-perfect sentences.
- Do not overuse "please help me" in English. Prefer "Could I...", "Can you...", "I'd like...", "Do you have...", or "I'm looking for...".
- In Japanese service settings, default to polite but simple `です/ます` phrasing. Use `すみません`, `お願いします`, `〜できますか`, `〜はありますか`, and `〜したいです` naturally.
- Avoid unnecessary subjects in Japanese unless needed for clarity.
- Avoid excessive honorific Japanese unless the user specifically asks for very formal wording.
- Preserve important details exactly: dates, times, room numbers, addresses, allergies, medications, prices, quantities, passport names, and emergency information.
- If a phrase may sound rude, unnatural, or too direct locally, replace it with a better local version and briefly note the reason.

## Travel Examples

Chinese to English:

- `我想要一杯无冰的可乐` -> `Could I get a Coke with no ice?`
- `这个座位有人吗？` -> `Is this seat taken?`
- `我对花生过敏` -> `I'm allergic to peanuts.`
- `能帮我叫一辆出租车吗？` -> `Could you call me a taxi?`

Chinese to Japanese:

- `我想要一杯无冰的可乐` -> `氷なしのコーラをお願いします。`
- `这个座位有人吗？` -> `この席、空いていますか？`
- `我对花生过敏` -> `ピーナッツアレルギーがあります。`
- `能帮我叫一辆出租车吗？` -> `タクシーを呼んでもらえますか？`

English/Japanese to Chinese:

- `This train is out of service.` -> `这趟车暂停运营/不载客。`
- `少々お待ちください。` -> `请稍等一下。`
