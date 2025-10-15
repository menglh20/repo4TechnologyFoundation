# GIX Beethoven

###### Linghao Meng 2430494

### 0 Description

In this repo, we are building a simple **music composer** called **"GIX Beethoven"** — a Python program that can automatically generate short melodies based on structured randomness and musical logic. 
The goal is not to create complex compositions, but to explore how a computer can "think musically" using programming concepts such as loops, randomization, and modular design.

---

### 1 Implementation

#### 1.1 Input

- **Required Information:**
  - Musical **scale** or **key** (e.g., C major, A minor)
  - Desired **tempo** (e.g., 120 beats per minute)
  - Desired **length** of composition (e.g., number of bars or measures)

- **User Input Decision:**
  - The program **should allow optional user input** for key, tempo, and length.
  - If the user does not provide input, the program can generate defaults randomly.
  - **Rationale:** 
    Allowing user input makes the program more interactive and gives users control over the “mood” of the melody (e.g., happy in C major or sad in A minor), but having defaults ensures the program runs without requiring any input.

- **Possible Input Example:**
  ```python
  key = "C_major"
  tempo = 100
  length = 8  # 8 bars

#### 1.2 Representation

- **Notes Representation:**

  - Use **strings** to represent musical notes:

    ```
    ["C4", "D4", "E4", "F4", "G4", "A4", "B4", "C5"]
    ```

    - Each note includes its letter and octave (e.g., “C4” means middle C).

- **Duration Representation:**

  - Represent durations using **fractions** or **beat counts**:

    ```
    1.0 → quarter note
    0.5 → eighth note
    2.0 → half note
    ```

  - Combine note and duration as a tuple:

    ```
    ("C4", 1.0)
    ```

- **Melody Representation:**

  - A melody can be a **list of (note, duration)** pairs:

    ```
    melody = [("C4", 1.0), ("E4", 0.5), ("G4", 0.5), ("C5", 2.0)]
    ```

------

#### 1.3 Output

- **Program Output:**

  - A **generated melody**, represented as a list or sequence of notes with durations.
  - Optional: A **MIDI file** that can be played using any media player.
  - Optional: A **text file** showing the sequence in readable form.

- **Example Outputs:**

  - **Console Output:**

    ```
    Generated Melody:
    C4 (1.0) → E4 (0.5) → G4 (0.5) → C5 (2.0)
    ```

  - **MIDI Output:** `output.mid`

  - **Text Output:**

    ```
    Melody in C Major, 8 bars, tempo 100 BPM
    ```

------

#### 1.4 Logic

- **Note Selection Logic:**

  - Define a **scale** (e.g., notes in C major).
  - Randomly choose the next note **within the scale**.
  - Optionally bias the next note based on the previous one (e.g., avoid large jumps).

- **Duration Logic:**

  - Randomly choose durations based on a weighted pattern:
    - 40% quarter notes
    - 30% eighth notes
    - 20% half notes
    - 10% rests

- **Termination Logic:**

  - Stop when total duration reaches the target length (e.g., 8 bars).
  - Optionally, end on the tonic (root note) to make the melody sound “finished.”

- **Pseudocode Example:**

  ```
  while total_duration < target_duration:
      note = random.choice(scale)
      duration = random.choice(weighted_durations)
      melody.append((note, duration))
  ```

------

### 2 Thoughts

- **Challenges:**
  - Randomness can produce unmusical or repetitive results.
  - Balancing randomness and structure is key for “pleasing” melodies.
  - Creating harmony or multi-instrument compositions would require more complexity.
- **Extensions:**
  - Add **chord progressions** and harmonization.
  - Implement **Markov chains** for pattern-based note prediction.
  - Allow export to **MIDI or WAV** files for playback.
  - Train a small **machine learning model** to imitate simple melodies.