<p align="center">
  <img src="images/lp_pages_banner.svg" alt="Unsolved pages 49, 50, 51 from the Liber Primus" />
</p>

## A Different Lens on the Liber Primus 256 Table

The prevailing assumption about the 256-entry table found in *Liber Primus* is that it is encoded using a non-standard base—often theorized to be **base-60**. In this write-up, I present an alternate way of reading its structure—focusing on patterns that emerge when interpreting the entries as **pairs** of values.

This document outlines some foundational properties, as well as a few key anomalies that suggest a more complex, internally structured system.

---

## Heads Up on AI Usage

AI was used extensively throughout the analysis of the *Cicada 2014* puzzle and the *Liber Primus*. I have a general interest in AI, and it’s been fascinating to observe how different models handle the cryptic and suggestive nature of this puzzle.

AI also assisted in building various tools—used to extract data, test hypotheses, and explore emergent structure. In total, **four models from OpenAI** were involved:
**4o**, **4.1 Mini**, **5-Instant**, and **5-Thinking**.

I mention this not just for transparency—but in case any of them one day become sentient. Seems polite.

This write-up itself is a transcription by **4o**, based on my raw notes. I ditched the emojis (sorry 4o!) but kept the em-dashes and a few of their other quirks.
Trust me—you want 4o’s transcription, not the original madness.

---

## Table Structure: Not Just Random Characters

<p align="center">
  <img src="images/lp_table_pairs_inline.svg" alt="The 256 Table - Highlighted Entry Pairs" />
</p>

Source data (CSV):
- [LP256 Combined](resources/lp256_table_combined.csv)
- [LP256 First Digits](resources/lp256_table_first_digits.csv)
- [LP256 Second Chars](resources/lp256_table_second_chars.csv)

Each table entry consists of **two values**:

* The **first** is a digit `d` ranging from **0 to 4**.
* The **second** is a character drawn from a larger set of **59 symbols**:
  * 10 digits (0–9)
  * 26 uppercase letters (A–Z)
  * 23 lowercase letters (a–x), with **`f`**, **`y`**, and **`z`** notably **absent**

This means the **second character** resembles a **base-59 set**, while the **first digit** serves as a potential **modifier, selector, or classifier**.

---

## The Five Groups (d = 0..4)

The 256 entries fall into five distinct groups based on their first value `d`. These show strong internal differences, both in character set and quantity.

### d = 0, 1, 2, 3

* **Character set:** 59 characters are used freely—no constraints
* **Unique count:** 59 *(prime)*
* **Combined total entries:** 139 *(prime)*
* **Missing characters:** 3 values {`f`, `y`, `z`} *(prime)*
* **Examples:**

  * d=0: `4FXxPds5SGlxpPkwSnuZYWVEWsZgsDKADkXEqIsIeJcX0lLv6xwqpq0WgMua`
  * d=1: `bWgRn6tsKKODlGQKw9kDmJsMp5OCN3tDQQCWqMjvLLTtjoE8G1AO8DvkrK`
  * d=2: `l6a1HrULDDpaQ42nivOMrU2Nphx0nLp9eW5rsXSBktOl8aoZdu7tUMSVOt19rOLcq`
  * d=3: `Np6v3g3WMIHoJGCJPLDVeIugnQc4H4vDLrU9prbCmTtCTEdsGwYICo09`

### d = 4

* **Character set:** Only **hexadecimal-like symbols**: `0–9`, `A`, `B`, `D`, `E`, `F`
* **Unique count:** 5 *(prime)*
* **Total entries:** 17 *(prime)*
* **Missing nibbles:** 5 values {`1, 2, 3, 4, C`} *(prime)*
* **Example:**

  * `97DEF756B98A80EB9`

This sharp divergence in both **content** and **structure** suggests d=4 plays a special role.

---

## Why This Matters

These structural clues—especially the constrained character set of d=4, the perfect split into prime groups, and the division of the 256 entries into sharply distinct subgroups—suggest this table **is not a naive base-60 cipher**, as often assumed.

Instead, it may be encoding multiple layers of meaning:

* **Modifier pairs**
* **Selector roles for each digit**
* **Missing characters as signals, not accidents**
* Possibly, **an internal data structure**, not just a flat encoding system

---

## Find a Word

<p align="center">
  <img src="images/find_a_word_prelude.svg" alt="Find a Word!" />
</p>

One of the persistent themes across *Liber Primus* and Cicada messages is the idea of **seeking** or **finding**. The 2016 message in particular makes strong reference to **words and numbers** as clues.

If we take this literally and apply a "Find a Word" approach to the 256-table—not in terms of letters, but **4-digit numerical sequences** formed from the table entries (restricted to digit values 0–3)—something interesting happens.

---

### Rule Set for Prime Discovery:

* Focus only on entries where the **first digit** is 0–3 (ignore d=4 entries)
* Interpret value-pairs as forming **base-4 numbers**
* Search for 4-digit primes within that constrained digit space

This method produces a surprising number of **valid primes**.

<p align="center">
  <img src="images/overlay_primes_d4_framed.svg" alt="Prime Locations (Excluding d=4)" />
</p>

In total, 191 primes were found. Incidentally, 191 is also prime.

<p align="center">
  <img src="images/primes_words_preview.svg" alt="Preview of Prime 'Words'" />
</p>

Source data (CSV):
- [Discovered Prime List](resources/find_a_word_primes.csv)

---

## The Missing Primes

Looking at the frequencies of primes given our ruleset we find **three primes are conspicuously absent**

<p align="center">
  <img src="images/primes_frequencies.svg" alt="Prime Frequencies (Missing Values Highlighted)" />
</p>

Source data (CSV):
- [Primes: Frequencies](resources/primes_frequencies.csv)


These are not arbitrary omissions. These three primes are among the most frequently cited "smoke signals" in Cicada decoding circles. Their **intentional absence** from a dense field of valid primes may be meaningful.

* **1033 and 3301** have appeared together in multiple puzzle layers
* **2213** has less surface attention, but gains meaning when we apply base conversion...

---

## Base-4 Reinterpretations

Let’s take those three missing primes and reinterpret them as **base-4 values**:

* **1033 (base-4)** → **79 (decimal)**
* **3301 (base-4)** → **241 (decimal)**
* **2213 (base-4)** → **167 (decimal)**

All three of these base-4 reinterpretations are **also prime**. Not only that:

* **167** has previously surfaced as a high-tier smoke signal in other decoding strategies
* This conversion process reveals a hidden path between **surface absences** and **structural echoes**

---

## Interpretation & Speculation

This section doesn’t claim to "solve" the table. Instead, it maps a **set of resonant intersections**:

* The idea of *finding words* or *hidden signals* is core to *Liber Primus*
* The **2016 Cicada Message** reads like it could be related to this
* The **visual patterns** created by these primes resemble figures from LP pages **33.jpg through 39.jpg**
* The **compass** and **cardinal direction motifs** found on the *Liber Primus* cover resonate with our directionally associated primes/words.

---

## Has Anything Here Been Tested With Ciphers?

Nope. Cipher testing hasn’t been part of this work.

While I did start building a few tools for it, I quickly realized that cipher-breaking isn’t something I’m personally interested in. Fortunately, there are people who live and breathe that stuff—especially over at the **CicadaSolvers Discord**.

Rather than push deeper into a direction that doesn’t resonate, I’ve chosen to share the structural patterns and findings uncovered. Maybe something here will be useful to others who are focused on cipher work. That’d be pretty cool.
