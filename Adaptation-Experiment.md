## Overview

This experiment determines subjects' baseline scale for the adjectives "tall", "bent", and "plain", then attempts to widen or narrow their perception by having an "interlocutor" assert either that the subject's most ambiguous scale point is, or is not, {adjective}, or that the most/least prototypical point on the scale (i.e., 5 or 1) is, or is not, {adjective}. After this, the subject's perception is re-tested.

## Flags

1. `condition=`

    - `ambiguous` – The "exposure" phase of the experiment is structured around the subject's most ambiguous scale point.

    - `prototypical` – The "exposure" phase of the experiment is structured around either the most or least prototypical scale point.

2. `subcondition=`

    1. Ambiguous condition:

        - `pos` – The interlocutor asserts that the subject's ambiguous scale point is {adjective}.

        - `neg` – The interlocutor asserts that the subject's ambiguous scale point is not {adjective}.

    2. Prototypical condition:

        - `pos` – The interlocutor asserts that the most prototypical scale point is {adjective}.

        - `neg` – The interlocutor asserts that the least prototypical scale point is not {adjective}.

        - `int` – The interlocutor asserts that the most prototypical scale point is **very** {adjective}.

        - `int2` – The interlocutor asserts that the most prototypical scale point is **definitely** {adjective}.

        - `too` – The interlocutor asserts that the most prototypical scale point is **too** {adjective}. The question the interlocutor poses during posttest trials asks if the object pictured is "too {adjective}".

3. `voice=`

    - `en` – The interlocutor is a female-sounding native speaker of English.

    - `ch` – The interlocutor is a female-sounding native speaker of Chinese who speaks accented English.

    - `z` – The interlocutor is a computer-generated voice that sounds obviously robotic ("Zarvox").

## Trial sub-types

### Calibration

Type: single-stim

Display an image and ask the subject to decide if the image has a particular property (tall, bent, plain). Subject responds with the keyboard.

### Exposure

Type: single-stim

Display an image and play an audio clip describing the image. Subject does not respond.

### Posttest

Type: single-stim

Contain two sub-trials. First displays an image and plays an audio clip asking if the subject sees an {object} with {property}. Second displays a prompt and allow the subject to respond using the keyboard.

### Attention

Type: single-stim

Contain two sub-trials. First flashes a colored plus sign on the screen. Second asks the subject what color the plus sign was and allows the subject to respond using the keyboard.

## Experiment timeline

1. Calibration block

2. Exposure-Posttest block

    1. Exposure trials (increasing number -- 2, 2, 6, 7, 7, 4)

    2. Posttest trials (3)

    3. (Attention trial -- after exposure trial 5, 10, 17, and 22)

3. Calibration block