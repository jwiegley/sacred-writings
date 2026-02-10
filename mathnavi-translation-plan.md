# Translation Plan: The Mathnaví of Bahá'u'lláh

## Overview

- **Source:** `/Users/johnw/work/translation/sacred-writings/mathnavi-persian.txt`
- **Output:** `/Users/johnw/work/translation/sacred-writings/mathnavi-english.md`
- **Total lines:** 956 (approximately 318 couplets in 478 verse-lines with blank separators)
- **Target style:** Shoghi Effendi's translation register (Hidden Words, Kitáb-i-Íqán, Gleanings, Prayers and Meditations)
- **Method:** Team-based review using the `/persian` skill with 6 specialist agents

---

## Style Reference: Shoghi Effendi's Translation Voice

The following characteristics must be maintained consistently across all sections:

### Vocabulary
- **Preferred terms:** "Daystar" (not "Sun" for خورشید in epithets), "effulgence," "resplendence," "vouchsafe," "bestir," "transcendeth," "abideth," "dawning-place," "celestial"
- **Avoid:** "loving-kindness" (Protestant register), "infidels" (modern baggage; use "the faithless" or "the godless"), "Ho!" sparingly
- **Verbs:** Prefer "bestow," "vouchsafe," "shed upon," "rain down" for divine action; avoid flat verbs like "give," "grant," "get"

### Grammar
- Archaic forms: Thou/Thy/Thee/Thine, hath/doth, -eth endings for third person
- Subjunctive mood: "may," "might," "mightest"
- Inverted syntax for emphasis where natural
- "Unto" constructions for dignified indirect objects

### Key Term Decisions (initial guidance from Section 1 draft; subject to revision)
| Persian | English | Notes |
|---------|---------|-------|
| خورشید (in epithets) | Daystar | Shoghi Effendi's characteristic word |
| بقا | everlasting life | Not merely "eternity" |
| لقا | countenance / the Divine Presence | Context-dependent |
| کوثر | Kawthar | Bahá'í transliteration |
| طور | Sinai | Standard |
| کن فکان | "Be, and it is" | Qur'ánic formula |
| بها | glory | Preserves resonance with Bahá'u'lláh's name |
| نثار | sacrifice / offering | The scattering of self before the Beloved |
| درد | dregs | Also carries meaning of "pain" (double sense) |
| جان | soul | Not "spirit" (روح = spirit) |
| مرهون | beholden | Not "enthralled" |
| مُلتَمِس | suppliant | Not merely "seeker" |
| بهجت | rapture | Not merely "delight" |
| ملحد | the godless | Not "infidel" |
| افسرده | quenched / frozen | Not merely "dimmed" |

---

## Section Map

| # | Lines | Couplets | Theme | Status |
|---|-------|----------|-------|--------|
| 1 | 1-62 | 20 | Invocation and supplication | **COMPLETE** |
| 2 | 63-116 | 18 | Declaration of purpose, the Lote-Tree of the heart | **COMPLETE** |
| 3 | 117-236 | 40 | The Divine Spring (contrast with earthly spring) | **COMPLETE** |
| 4 | 237-308 | 24 | Supplications, caution, spiritual traversal | **COMPLETE** |
| 5 | 309-376 | 23 | Liberation from self, the two Khidrs, the hunt for meaning | **COMPLETE** |
| 6 | 378-478 | 34 | Annihilation of names, new eyes, the Day that never ended | **COMPLETE** |
| 7 | 480-568 | 30 | Steadfastness, divine power, the candle, fire of Bahá'u'lláh | **COMPLETE** |
| 8 | 569-640 | 24 | Sacrifice, prophetic figures, the Staff, Párán | **COMPLETE** |
| 9 | 641-740 | 33 | The Beloved's beauty and its effects | **COMPLETE** |
| 10 | 741-842 | 34 | Senses consecrated, love, heart as Throne, beyond union/separation | **COMPLETE** |
| 11 | 843-956 | 38 | The caveat, the Ney, the king humbled, exile's lament | **COMPLETE** |

**Note:** Section 1 of the original thematic analysis (lines 1-116) has been split into two translation sections (1 and 2) because the shift at line 63 -- where the poet pivots from supplication to declaration -- represents a natural translation boundary. All other sections follow the thematic analysis.

---

## Workflow Per Section

### Step 1: Preparation
1. Read the Persian source lines for the section
2. Read the completed translation of the immediately preceding section to maintain continuity of tone, vocabulary, and key term decisions
3. Identify any new terminology not yet in the Key Terms table above; add decisions
4. Note any cross-references to earlier or later sections

### Step 2: Initial Draft
1. Produce a complete draft translation of all couplets in the section
2. Apply Key Term decisions from the table above as a starting point; the team may revise any decision if a stronger rendering emerges
3. Maintain the Shoghi Effendi register throughout
4. Preserve the couplet structure (each bayt rendered as a two-line unit)

### Step 3: Team Review
1. Create team: `TeamCreate` with `team_name: "persian-translation"`
2. Spawn 6 reviewers in parallel via the `Task` tool:
   - **diction-grammar** (`persian-pro`): Word choice precision + syntactic correctness
   - **beauty-eloquence** (`persian-pro`): Literary quality + rhetorical power
   - **modern-standards** (`persian-pro`): Clarity and accessibility within archaic register
   - **bwc-style** (`persian-pro`): Shoghi Effendi style fidelity + terminology
   - **back-translator** (`general-purpose`): Independent back-translation + semantic verification
   - **oral-spiritual** (`persian-pro`): Oral fluidity, spiritual potency, cadence, and devotional impact when read aloud
3. Each reviewer receives: source text, draft translation, terminology brief, preceding section for context
4. Wait for all 6 responses

### Step 4: Synthesis
1. Collect all reviews
2. Apply conflict resolution priority:
   - **Meaning fidelity** (back-translator) -- highest
   - **Terminology compliance** (bwc-style)
   - **Grammatical correctness** (diction-grammar)
   - **Oral fluidity and spiritual potency** (oral-spiritual) -- the translation must move the hearer
   - **Register and style** (beauty-eloquence + bwc-style)
   - **Modern accessibility** (modern-standards)
   - **Aesthetic preferences** (beauty-eloquence) -- lowest when conflicting
3. Produce revised final translation
4. Update the Key Terms table if new decisions were made
5. Append the section to `mathnavi-english.md`

### Step 5: Cleanup
1. Shut down all teammates
2. Delete the team with `TeamDelete`
3. Update this plan document (mark section as COMPLETE)

---

## Special Considerations by Section

### Section 1: Invocation and Supplication (Lines 1-62) -- RE-TRANSLATION
- The original 5-agent translation exists in `mathnavi-english.md` and should be provided to all reviewers as a **reference draft**, not as a fixed starting point
- The lead translator should produce a fresh draft informed by, but not bound to, the original; the addition of the oral-spiritual reviewer opens the door to improvements the first pass could not catch
- Key term decisions from the original (see table above) are starting guidance; the full 6-agent team may propose revisions to any of them
- The quality metrics from the original 5-agent review (see below) identify known weaknesses: scores of 7-7.5 in diction, eloquence, accessibility, and style fidelity indicate room for improvement
- Pay particular attention to the oral-spiritual dimension: the invocation opens the entire poem and sets the devotional tone for everything that follows; it must be stirring when read aloud

### Section 3: The Divine Spring (Lines 117-236)
- Contains the **án bahárán / ín bahárán** refrain (6+ contrasting couplet-pairs)
- The parallel structure must be rendered consistently in English
- Consider a recurring "That spring... / This spring..." pattern
- Longest single thematic unit (40 couplets); may need extra care with pacing

### Section 5: The Two Khidrs (Lines 309-376)
- Contains 6 parallel contrasting couplets comparing the original Khidr with "this Khidr"
- The áin/ín (that/this) parallel structure recurs; maintain same pattern as Section 3
- The hunt imagery at the end uses wordplay: گوران (wild asses) / گور (grave)

### Section 6: Annihilation of Names (Lines 378-478)
- Contains the **qadam/qidam** wordplay (footsteps/eternity) -- untranslatable pun
- The two-stage parable of the mystics requires careful narrative framing
- Theologically dense; back-translator review is especially critical here

### Section 7: The Candle Allegory (Lines 480-568)
- Contains Bahá'u'lláh's full name spoken aloud (line 543): a climactic moment
- The candle/lamp allegory is extended and intricate (oil, wick, glass, wind)
- Paradoxes of divine will (water becomes fire, lion becomes sparrow)

### Section 8: The Staff and Párán (Lines 569-640)
- Rapid sequence of prophetic archetypes (Abraham, Christ, Noah, Moses)
- Four parallel contrasts for the Staff
- The **White Hand inversion**: "This is not the white hand that appeared from the command; this is the white hand that *brings* the command into being" -- pivotal theological point

### Section 10: The Ney Passage (Lines 843-956)
- Deliberate structural allusion to Rúmí's Mathnaví
- The **maní - mím = ney** letter-play: when the م of منی (selfhood) burns away, only نی (the reed-flute) remains -- needs a footnote
- The poem ends abruptly mid-lament without formal closure; do not add artificial closure

---

## Quality Metrics

### Baseline from Section 1 (original 5-agent pass)

The original 5-agent translation of Section 1 is preserved in `mathnavi-english.md` as a reference. It was produced without the oral-spiritual reviewer and scored as follows:

| Reviewer | Dimension | Score |
|----------|-----------|-------|
| diction-grammar | Diction | 7/10 |
| diction-grammar | Grammar | 8/10 |
| beauty-eloquence | Beauty | 7.5/10 |
| beauty-eloquence | Eloquence | 7/10 |
| modern-standards | Accessibility | 7/10 |
| bwc-style | Style fidelity | 7/10 |
| bwc-style | Terminology | 8/10 |
| back-translator | Semantic fidelity | 7.5/10 |
| oral-spiritual | Oral fluidity | *(not reviewed)* |
| oral-spiritual | Spiritual potency | *(not reviewed)* |

These scores represent a baseline to improve upon, not a ceiling. The re-translation of Section 1 with the full 6-agent team should aim to surpass these marks across the board.

**Target for all sections (including Section 1 re-translation):** 8+ across all dimensions.

### Section 1 Re-translation Scores (6-agent pass)

| Reviewer | Dimension | Score |
|----------|-----------|-------|
| diction-grammar | Diction | 8/10 |
| diction-grammar | Grammar | 9/10 |
| beauty-eloquence | Beauty | 7/10 |
| beauty-eloquence | Eloquence | 7/10 |
| modern-standards | Accessibility | 8/10 |
| bwc-style | Style fidelity | 7.5/10 |
| bwc-style | Terminology | 8/10 |
| back-translator | Semantic fidelity | 7.5/10 |
| oral-spiritual | Oral fluidity | 7/10 |
| oral-spiritual | Spiritual potency | 8/10 |

These scores were for the draft; the final synthesis addressed all flagged issues. Key corrections applied: "All-Glorious" for invocation, "Day-Star" hyphenation, restored "like unto Thee" in Couplet 1, fixed عیان→"manifest" (not "resplendent"), restored triple کنون ("now"), fixed broken candle metaphor, "Slay" for "Put to death," removed interpolations ("luminous," "pure," "for all to behold"), "beyond all how and why" for بیچون و چرا.

### Lessons from the Original Section 1 Pass (guidance, not constraints)
The following observations emerged from the first 5-agent review. They are useful starting points for all sections, including the Section 1 re-translation, but the 6-agent team is free to arrive at different conclusions:

1. **Use Shoghi Effendi's signature vocabulary where warranted:** "Daystar," "effulgence," "vouchsafe," "resplendence," "transcendeth" -- but test each against oral fluidity; an elevated word that stumbles on the tongue may need a different elevated word
2. **Preserve Persian wordplay where possible:** The بکش (draw/slay) pun in Couplet 16 was the most frequently flagged issue; watch for similar devices throughout
3. **Avoid register drops:** Every verb and noun should be scrutinized; "grant" → "vouchsafe," "give" → "bestow," "holding" → "bearing"
4. **بها always carries a self-referential resonance** to Bahá'u'lláh's name; render as "glory" to preserve this
5. **The transformative imperative** (کن = make/transform) must not be flattened to mere granting/giving
6. **Pronoun consistency:** Use neuter pronouns for inanimate mystical images (drop, mote, seed)
7. **Oral dimension (new):** The opening invocation sets the devotional tone for the entire poem; every line must carry the listener forward, not merely convey information

---

## Continuity Tracking

After each section is completed, record here any new stylistic decisions, recurring images, or terms that must carry forward:

### Section 1 → Section 2 Handoff
- The tone shifts from supplication to declaration at line 63
- The poet begins to speak in his own voice about his mission
- Key images introduced: drop/ocean, mote/light, seed/heaven, sword/fire, bat/sun
- The imperative voice (addressed to the Divine Beloved) continues but gains an element of self-assertion
- **Stylistic directive (applies to all sections):** Exercise restraint in all choices. Maintain a beautiful, lofty tone without being heavy-handed or theatric. Remove interpolations not present in the Persian. Let images speak for themselves.
- **New Key Term decisions from Section 1 re-translation:**
  - "Day-Star" always hyphenated (per Shoghi Effendi convention)
  - "He is the All-Glorious" (not "Most Glorious") for هوالابهی
  - "manifest" for عیان (not "resplendent")
  - "beyond all how and why" for بیچون و چرا
  - "offering" for نثار (not "sacrifice")
  - "abode" preferred over "dwelling-place"
  - "countenance" preferred over "visage"

### Section 2 → Section 3 Handoff
- The tone shifts from imperative/declarative to descriptive/ecstatic at line 117
- The "Divine Spring" theme dominates: the ān bahārān / īn bahārān refrain contrasts earthly spring with spiritual spring
- Key images introduced: pavilion/tent on firmament, Josephs of the spirit, the holy Nightingale, salamander in fire, anemones/verities
- The voice oscillates between description (third person) and direct address to the Beloved
- **New Key Term decisions from Section 3:**
  - "quickeneth" preferred for "gives life" (Shoghi Effendi signature verb)
  - "claimeth the soul" for جان درکش کند (death/life contrast must be unmistakable)
  - "Sabá" (transliterated) for سبا/صبا (the east wind), NOT "Sheba"
  - "quaff" preferred over "drain" for کشد جام (drinking the cup)
  - "confidant" for محرم (intimate/initiate, not merely "one worthy")
  - "base ones" for ناکسان (consistent throughout; not "lowly ones")
  - "firmament of being" for فلک هستی (not "sphere of being")
  - "pitched" for pavilion/tent imagery (not "raised")
  - نگار varied as "Beauteous One" or "Fair One" (not always "Beloved")
  - "purged" preferred over "purified" for removing envy/stain
  - فتوح = spiritual openings/victories manifold (not "kinds of victory")
  - لجلاج = tumult/turmoil (not "trembling")
  - "sacrifice thy soul" preferred over "lay down thy soul" for جان فدا

### Section 3 → Section 4 Handoff
- The tone shifts from ecstatic description of the Divine Spring to supplication and then a dramatic cautionary pivot
- At line 282, a voice intervenes: "God, God, O worthy man, speak not the secret of Truth before the ignorant" — the poet checks his own ecstasy
- After the caution, the poetry pivots to mystical flight/traversal imagery
- Key images: Ark/enthronement, musk-pod/treasury, thorn from rose-garden, candle in glass, wings of meaning, folding of the earth
- **New Key Term decisions from Section 4:**
  - Riḍván (transliterated, not "Paradise") for رضوان — per Bahá'í convention
  - "knowledge innate" for علم لدنّی (Qur'ánic: knowledge from the Divine Presence)
  - "intimation" for رمز (consistent with Section 2)
  - "accord with" for بساز (not "deal gently with")
  - "abased one" for ذلیّ (not "lowly one" — avoids confusion with ناکسان)
  - "enthroneth" for بر نشاند (seated/enthroned, not merely "raised")
  - قَدَم = footsteps / قِدَم = eternity (the wordplay pair)
  - طیّ الارض = "the spiritual folding of the earth" (Sufi technical term)
  - Remove ALL exclamation marks in sacred text translation (per Shoghi Effendi convention)
  - "beside himself" for بی خود (not "self-forgetting")
  - "vouchsafe" preferred over "grant" for divine giving
  - "gate of" (not "portal unto") for باب از

### Section 4 → Section 5 Handoff
- The tone shifts from mystical instruction/traversal to liberation from self, then builds through the Khiḍr contrasts to the hunt for meaning
- The "That... / This..." parallel structure (ān/īn) from Section 3's Divine Spring returns for the Khiḍr contrasts (4 couplets)
- The section closes with a warning that the stranger is present — echoing Section 4's cautionary voice ("God, God, O worthy man, speak not the secret...")
- Key images: snare of clay, garment of limitations, shadow of the Khiḍr, wellsprings of life, falcon from the forearm, Símurgh, key of "Be," spring-garden of the soul
- The hunt imagery (wild asses, falcon, Símurgh) builds from mundane to transcendent
- **New Key Term decisions from Section 5:**
  - "divest" preferred over "strip" for برهنه شو (more elevated register)
  - "wafteth" for breezes (Shoghi Effendi's signature verb, confirmed as convention)
  - "bestoweth" preferred over "lavisheth" for انفاق (selfless giving, not excess)
  - تجلّی = "effulgence" in light-imagery contexts (not merely "revelation")
  - "return" (not "come back") for باز آ
  - "occasion" (not "time") for فرصت in elevated register
  - "loose" (not "send aloft") for falconry imagery — proper term
  - "unlock" (not "unseal") when paired with "key" (مفتاح)
  - "unfold" for revealing hidden meanings (Shoghi Effendi characteristic)
  - "nigh" preferred over "present" for closing warnings (more archaic weight)
  - "as one" preferred over "alike" for چون هم (more precise)
  - بس = "without number" or "in profusion" (not "beyond all reckoning" — reserve that for بی‌شمار/بی حد)

### Section 5 → Section 6 Handoff
- The tone shifts from narrative instruction (Khiḍr contrasts, the hunt) to ecstatic annihilation, then to theological parable (the two knowers)
- The opening couplets recall Section 3's invocatory style (O breeze... O cloud...) before plunging into the annihilation theme
- The two-knowers parable (couplets 22-30) requires careful narrative framing: the first knower recalls the Day of "Am I not?" as a past event; the second declares it ongoing
- The section closes with a four-couplet anaphoric chain (تاکه... / That thou mayest...) that echoes Section 4's closing traversal imagery
- **New Key Term decisions from Section 6:**
  - "transmute" for alchemical transformation of fire→light (not merely "transform")
  - "oblivion" for بی‌هوشی (not "its absence" — too vague)
  - "sempiternal" for سرمدی vs "everlasting" for باقی (distinct theological registers)
  - "dawned" for Days manifesting from God's Presence (not "come forth")
  - "fathom" for واقف شدن in elevated contexts (not "become aware of")
  - "a marvel" for شگفت (not "wondrous" — more restrained)
  - "One asked of a knower" for parable openings (not "A questioner said unto a knower")
  - Inverted word order for paradox lines: "Drunken became the sober" (not "The sober became drunken")
  - "mark this well" for بدان in emphatic contexts (not "know this")
  - "attain unto even the fragrance" for بو برد (fuller rendering of the Persian idiom)
  - "discern" for بر پی بردن in knowledge contexts (not "attain unto")

### Section 6 → Section 7 Handoff
- The tone shifts from theological parable (the two knowers, the Day that never ended) to a powerful first-person declaration of steadfastness, then builds through divine sovereignty to the extended candle/lamp allegory
- Bahá'u'lláh's full Name is spoken aloud for the first time in the poem (couplet 22, line 543) — the climactic moment of the entire Mathnaví to this point
- The candle allegory (couplets 9-16, 18, 21) maps onto the Qur'ánic Verse of Light (24:35): glass (زجاج), oil (دُهن), wick (فتیله), wind (باد)
- Prophetic archetypes are addressed directly: Abraham/Ishmael (ذبیح الله, "Sacrifice of God"), Christ (روح الله, "Spirit of God")
- The section closes with the Nightingale returning as Host of the spirit — a cyclical image
- **New Key Term decisions from Section 7:**
  - "inquiry" for تحقیق (not "learning" — تحقیق = investigation/realization specifically)
  - "Ṣafdar" transliterated (title of Imám 'Alí, "breaker of ranks") — footnote candidate
  - "sovereign Moon" for شاه مه (preserved as distinctive image in this poem)
  - "Sovereign of 'Verily'" for شاه انّما (Qur'ánic emphatic particle) — footnote candidate
  - "sustained" / "bidden it increase" for oil/wick allegory (not flat "given sustenance" / "made it grow")
  - "drawn its radiance" (not "gained") for receiving light from the Divine
  - "feedeth the spirit" for بر فزاید روح (not "increaseth")
  - "planted upon Sinai" for سدره بر سینا زدن (not "set upon")
  - "Sacrifice of God" for ذبیح الله (Abraham/Ishmael archetype)
  - "Spirit of God" for روح الله (Christ title in Islamic tradition)
  - "Splendour" for بهاج (preserves بها root connection)
  - "Host" for مهماندار (the One who receives/welcomes)
  - "ascension" for معراج (preserves Mi'ráj allusion)

### Section 7 → Section 8 Handoff
- The tone shifts from the fiery climax of Bahá'u'lláh's Name (Section 7) to the falcon returning to the King's arm — a moment of sovereign calm before the prophetic archetypes unfold
- The falcon/bird framing (couplet 1 falcon, couplet 18 bird of the soul) brackets the section's progression from obedience to transcendence
- The Staff litany (couplets 10-15) is the section's architectural backbone: sword → fire → wind → ark → spirit — building from destruction through purification to salvation
- The White Hand inversion (couplet 23) is the theological crux: Moses's White Hand was a miracle produced BY the Command; Bahá'u'lláh's White Hand is the source whence the Command itself proceeds
- The Dove's silence (couplet 9) echoes Section 4's cautionary voice
- Paran appears twice (couplets 8, 24), creating closure: from the fire that alights upon Paran to the Day when Paran dawns
- **New Key Term decisions from Section 8:**
  - "bestowed without price" for رایگان (not "given free" — register)
  - "keeping" for حفظ (creates deliberate echo across couplets 3-4, mirrors Persian triple حفظ)
  - "sustenance" for سر و سامان (not "means and array" — clearer)
  - "as a page" for چون ورق (not "as a leaf" — ورق = page/sheet, more vivid for tearing)
  - "obstinate denier" for جحود (one who denies despite knowing the truth — not merely "faithless")
  - "was made spirit" for گشت روح (varying from "became" to avoid double "became")
  - "traverse" preferred over "wing thy way" (more elevated)
  - "blazed forth" for نار... پدید (more vivid than "appeared" for fire imagery)
  - "His own Mount" for طور (differentiating from سینا/Sinai to preserve Persian's two-word distinction)
  - "appeared from the Command" for ز امر آمد پدید (not "brought forth by" — preserves directional sense)
  - "hath dawned" for آمد پدید in revelation contexts (more elegant than "hath been made manifest")
  - "Paran" without diacritics (per Shoghi Effendi's own usage in God Passes By)

### Section 8 → Section 9 Handoff
- The tone shifts from the prophetic archetypes and Paran's dawning (Section 8) to an extended ghazal-like meditation on the Beloved's beauty — more lyrical and intimate
- The fragrance opening (couplets 1-5) is sensory theology: musk-pod, ambergris, twin tresses — inviting embodied participation before the cosmic imagery begins
- The Símurgh passage (couplets 6-8) forms a three-couplet narrative arc: departure from Qáf, cosmic traversal, return with melodies — requiring connected punctuation and pacing
- The Moses/Christ typology (couplet 16) creates perfect parallel structure: "fire of Moses seeketh light / soul of Jesus seeketh spirit"
- The theological pivot at couplet 24 is crucial: everything described before it is suddenly reframed as merely the emanated Light, not the Beloved Himself
- The eye consecration sequence (couplets 29-31) builds moral escalation: injustice → grievous waste → positive revelation of purpose
- The Zulaykhá allusion (couplet 22) intensifies the Qur'anic reference: cutting the heart (not the hand) upon beholding divine beauty
- The protective closure (couplets 32-33) seals the section with intimacy — almost whispered
- **New Key Term decisions from Section 9:**
  - "the sense" for مشام (spiritual olfactory faculty, not literal "nostrils")
  - "holy Sabá" for سباى قدس (maintains Section 3 transliteration convention; NOT "zephyr" which is a west wind)
  - "Qáf" with diacritics (BWC standard transliteration for قاف)
  - "Símurgh" with diacritics throughout (BWC standard)
  - "the Placeless" for لا مکان (capitalized as divine epithet)
  - "affair" for کار in couplet 10 (preserves Persian pun: affair "grows long" like tresses)
  - "fair ones" for معشوقان (avoids awkward English plural "beloveds")
  - "snare" for کمند (not "lasso" — wrong cultural register)
  - "Champion of God" for صفدر يزدان (descriptive rendering; Section 7 used transliterated "Ṣafdar")
  - "brought unto the brink" for بلب (preserves lip/edge wordplay)
  - "Zulaykhá" with diacritics (BWC transliteration standard)
  - "whence thou hast thy life" for کزو هستت حيات (passive, faithful to Persian)
  - "precincts" for کوى (matches couplet 16's rendering; not "dwelling")
  - "the pearl of this hidden door" for درّ اين در خفيه (preserves dual meaning: درّ pearl + دَر door)

### Section 9 → Section 10 Handoff
- The tone shifts from the lyrical ghazal-like meditation on beauty (Section 9) to didactic-mystical instruction: consecrating the senses, defining love, the heart as God's Throne, and transcending union/separation
- The senses sequence (couplets 1-5) extends Section 9's eye consecration to all members: ear, eye, and the bird of the soul
- The love definition (couplet 9) is a structural keystone: "Love is this: that thou bring thy mortal soul to naught / And cast thy spirit and heart into the realm of the everlasting"
- The heart-as-Throne passage (couplets 14-18) is the theological center: the heart purified becomes بيت الله (House of God), then His Sinai, then the site of perpetual effulgence
- Couplet 15's chiastic structure ("He is hidden in the house, and the house is hidden in Him") is a devotional high point
- The beyond-union/separation teaching (couplets 24-34) is the section's philosophical climax: both union and separation are شرک (idolatry); one must soar beyond both like the Humá
- The Qur'ánic Mi'ráj allusions (Farthest Mosque / utmost nearness, couplet 22) create the section's most compressed theological statement
- **New Key Term decisions from Section 10:**
  - "denizens of darkness" for ظلماتيان (elevated register)
  - "secrets of the soul" for رازهای جانی (maintaining جان = soul distinction from روح = spirit)
  - "bereft of soul and self" for بيجان و سر (سر = head/ego/self, not "mind")
  - "bring to naught" for فانی کنی (Shoghi Effendi phrasing, not "render to naught")
  - "rain down" for ببار (not "shed" — preserves rain imagery)
  - "Hú" with diacritics for هو (BWC standard: lengthened vowel)
  - "Humá" with diacritics for هما (BWC standard)
  - "abode" for مقام in dwelling contexts (avoids double "become")
  - "burnt" for archaic past tense (British archaic, per Shoghi Effendi)
  - "wisdom" for عرفان (not "gnosis" — breaks Shoghi Effendi register)
  - "decree" for حکم (not "domain" — more precise)
  - "the Farthest Mosque" for مسجد اقصا (Qur'ánic proper noun preserved)
  - "His utmost nearness" for ادنای او (Qur'ánic ادنی Mi'ráj allusion)
  - "Rafraf" for رفرف (Mi'ráj term, no diacritics needed)
  - "affliction" for ناخوشی (bridges physical illness and spiritual suffering)
  - "idolatry" for شرک (precise BWC theological term)

### Section 10 → Section 11 Handoff
- The tone shifts from Section 10's philosophical instruction (consecrating senses, defining love, the heart as Throne, transcending union/separation) to a four-movement structure: theological caveat, the Ney revelation (deliberate Rúmí allusion), a king humbled by divine beauty, and Bahá'u'lláh's exile lament
- The Caveat (couplets 1-10) serves as a bridge: the poet reins in the listener after Section 10's soaring climax ("Soar beyond these twin summits, even as the Humá"), warning against vainglory and misunderstanding of "union"
- The union/revelation identification (couplet 4: "union with Him is naught but His revelation, which hath... been made manifest within thee") directly responds to Section 10's beyond-union/separation teaching — union is NOT a station to seek externally but a divine effulgence already deposited within
- The Ney passage (couplets 11-21) creates the poem's most celebrated structural allusion: the opening of Rúmí's Mathnaví ("Hear from the ney..."). Bahá'u'lláh reclaims the image: the ney is not the poet but the veil; the Ney-Player (نائی) is the divine Reality behind all lamentation
- The maní/mím/ney letter-play (couplet 19) is the poem's most intricate device: removing the letter م (mím) from منی (maní, selfhood) yields نی (ney, reed-flute). This required a footnote in the translation.
- The King Humbled (couplets 22-26) compresses a sovereign's annihilation into five couplets, ending with the devastating straw-in-wind simile — a narrative parable illustrating what the Ney passage teaches mystically
- The Exile's Lament (couplets 27-38) shifts to Bahá'u'lláh's direct biographical voice: the poem addresses Baghdad (Zawrá'), invoking Ḥusayn at Karbilá, Moses among the Egyptians, Christ among the tribes, and Joseph in the well. The comparisons are not ornamental but existential
- The poem ends abruptly mid-lament (couplet 38: "by this cage the very passage of breath is sealed") — no formal closure, no colophon, no doxology. The silence IS the ending: the nightingale's breath is literally cut off.
- **New Key Term decisions from Section 11:**
  - "Fair One" for نگار (capitalized as vocative epithet, per Section 3 convention)
  - "storehouse of the divine treasure" for مخزن کنز الهی (مخزن = storehouse, کنز = treasure; avoids English redundancy of "treasure-house of the treasury")
  - "Ney-Player" for نائی (capitalized: divine figure, the One behind the ney's voice)
  - "Ṣafdar" for صفدر (transliterated per Section 7 precedent; "Champion of God" only when expanded صفدر یزدان appears, as in Section 9)
  - "All-Bountiful" for وهّاب (BWC-confirmed: Shoghi Effendi uses this in Gleanings)
  - "'Iráq" with leading ayn and diacritics (BWC standard transliteration)
  - "Qáf" with diacritics (consistent with Section 9 rendering)
  - "Zawrá'" with accent and hamza (BWC transliteration for Baghdad's historical name)
  - "Ḥusayn" with underdot, "Karbilá" with accent (BWC standard)
  - "Yazíds" with accent (BWC standard pluralization)
  - "the Interlocutor" for کلیم (Kalímu'lláh = Moses; established rendering in this project)
  - "the Spirit of God" for روح الله (Rúḥu'lláh = Christ; BWC standard)
  - "way of escape" for راه (not "passage" — reserves "passage" for راه نفس in couplet 38)
  - Conditional "If there be" for گر بود (not optative "Would that" — preserves Persian grammatical mood)
  - "remained far short" for کوتاه ماند (verb is ماند = remained, not fell)
  - "sweetly hasten" for خوش بران (خوش = sweetly/gently, emotionally charged in exile lament)

### Translation Complete
All 11 sections of Bahá'u'lláh's Mathnaví (956 lines, approximately 318 couplets) have been translated into English in the register of Shoghi Effendi's translations. The translation was produced through an iterative process: an initial draft by a Persian-pro specialist agent, followed by parallel review from six specialist agents (diction-grammar, beauty-eloquence, modern-standards, bwc-style, back-translator, oral-spiritual), with synthesis applying a conflict resolution priority of meaning fidelity > terminology compliance > grammatical correctness > oral fluidity > register/style > accessibility.
