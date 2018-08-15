## Flags

This experiment when through a large number of iterations and is probably impossible to understand. Using URL parameters, the following aspects of the experimental design can be edited:

1. `version=`

    1. One-screen – Context images and target images are displayed on the same screen.

        - `basic` - A question is displayed with the images (see below), and the subject responds using buttons on-screen.

    2. Two-screen – Context images are shown first. Target image(s) are shown next, with the same question as in the `basic` version.

        - `spaced` – The simplest two-screen condition. Context screen includes the prompt, "Look at the colors of these shapes. On the next screen, you will answer a question about the colors of some other shapes."
    
        - `masked` – Some (or all) of the images on the context screen are "hidden" by a white box with a. dashed outline. Context screen includes the prompt, "Look at these shapes. Some shapes (marked by a dashed outline) might be hidden. On the next screen, you will answer a question about the colors of some other shapes."

        - `question-yn` – Adds the following question to the context screen, to which the subject responds using buttons on-screen: "Look at these {shape}s. On the next screen, you will see another {shape}. Do you think the next {shape} will be {target_color}?"

        - `question-rb` – Adds the following question to the context screen, to which the subject responds using buttons on-screen: "Look at these {shape}s. On the next screen, you will see another {shape}. What color do you think the next {shape} will be?"

2. `condition=` – This is version-dependent.

    1. If the version is `basic`:

        - `reg` – The prompt for trials has the format, "The {target_shape}s {are/are not} {target_color}."

        - `abs` – The prompt for trials has the format, "All of the {target_shape}s {are/are not} {target_color}."


    2. If the version is `question-yn` or `question-rb`:

        - `withinsubj` – Each subject sees all ratios (see below).

        - Else, each subject sees only one ratio, determined by the value of `condition`:

            - `ratio0` – 0 non-target shapes of the target color; 9 non-target shapes of the non-target color

            - `ratio3` – 3 non-target shapes of the target color; 6 non-target shapes of the non-target color

            - `ratio6` – 6 non-target shapes of the target color; 3 non-target shapes of the non-target color

            - `ratio9` – 9 non-target shapes of the target color; 0 non-target shapes of the non-target color

    3. If the version is any other two-display version:

        - `1shape` – The context and target shapes are always the same.

_**Note:**_ "Question" versions use only one shape per trial by default, i.e., they are all "display". All two-screen versions use only "reg" prompts, i.e., prompts are always of the format, "The {target_shape}s {are/are not} {target_color}.".

3. `color_condition=`

    - `5color` – The original design. The target color can be one of five colors: red, blue, orange, yellow, green, or purple.

    - `2color` – The target color can be either red or blue.