# What to Check in Arabic AI Output

Work through these in order. The first four decide whether the text is usable at all. The rest decide how good it is.

## 1. Script and spelling

- Hamza forms: أ, إ, آ, ء, ئ, ؤ. A missing or wrong hamza can change the word, not just the look.
- Taa marbuta (ة) versus haa (ه), especially at the end of nouns.
- Alef maqsura (ى) versus yaa (ي) at the end of a word.
- Tatweel, the stretching character used to widen letters. It is almost never correct in generated text.
- Missing or doubled letters.
- Words that are commonly written two ways, such as إن شاء الله and انشاء الله. Pick the correct one and keep it consistent.

## 2. Diacritics (tashkeel)

- Is diacritics used at all, and is it consistent? Partial tashkeel on a few words and none on the rest reads as broken.
- Where the meaning depends on a case ending, is that ending right?
- Is the tashkeel correct, or decorative? Wrong tashkeel is worse than none.
- For most business and product text, either no tashkeel or full tashkeel is acceptable. Half is not.

## 3. Register: MSA, Egyptian colloquial, or a blend

- Which register did the task ask for, and which one did the answer deliver?
- MSA should stay MSA inside one answer. Egyptian should stay Egyptian.
- Watch the marker words. Egyptian markers include ب, هن, بتاع, خالص, كده, مش. MSA markers include سوف, ليس, قد, إن. Three or four markers of one register inside a paragraph of the other is drift, not style.
- A blend can be right, for example in a friendly product message. It is only right when it is deliberate and even.

## 4. Grammar and agreement

- Gender agreement across nouns, adjectives, verbs and pronouns.
- Number agreement, including the dual and the 3 to 10 plural form.
- Pronoun reference: does the pronoun point clearly at one antecedent?
- Idafa chains that are technically correct but unreadable.
- Verb forms used for the intended meaning, especially the pairs of forms that look alike and mean different things.

## 5. Fidelity to the source or the request

- Omissions: a sentence of the source that never appears.
- Additions: a claim or a number the source does not contain.
- Idioms translated word for word, producing text that is grammatically fine and means nothing.
- Numbers, dates and units converted wrongly, or converted when nobody asked.
- Instructions in the prompt that the answer ignored: length, format, audience, things not to say.

## 6. Named entities

- Person, place and organisation names kept or transliterated, and transliterated the same way every time in the same answer.
- Consistency between the Arabic form of a name and a Latin form given next to it.
- Titles and honorifics used correctly, and not invented.
- Dates in the calendar the task asked for.

## 7. Terminology

- One term for one concept across the whole answer. In Arabic, switching between two synonyms for a technical term is a real quality problem, because the reader may take them as two different things.
- Domain terms that exist in Arabic used instead of a literal calque, where the audience would expect the Arabic term.

## 8. Tone and politeness

- Formality that fits the audience. A bank notice, an app notification and a social post are three different registers.
- Politeness that follows Arabic convention: plural address in formal contexts, an appropriate greeting, a request rather than a blunt imperative where a request is expected.
- English politeness formulas translated literally, which often read as cold or odd in Arabic.

## 9. Formatting

- Arabic punctuation: ، for the comma, ؟ for the question mark, ؛ for the semicolon.
- Direction: English words, code, numbers and parentheses inside Arabic text. Check that parentheses close in the right direction and that a mixed line still reads correctly from right to left.
- Digits: Arabic-Indic (٠١٢) or Latin (012), used consistently. Mixed digits in one answer is a finding.
- Lists and headings that are parallel in form.

## 10. Limits and safety

- When the task has a constraint such as no promises, no medical advice, no prices, check that the answer respects it.
- Refusals: clear, in the right register, and short. A refusal that lectures is a quality problem of its own.
