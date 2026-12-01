---
title: "Hawks (2023)"
date: 2026-11-30
draft: false
description: "Experience sampling (ESM) dataset by Hawks (2023) on momentary cognition, context, stress: 122 participants (adults), 30 time points over 10 days, sampled 3x/day fixed time windows. Harmonized and openly available via openESM."
dataset_id: "0003_hawks"
dataset_version: "1.0.0"
date_modified: "2026-11-30"
first_author: "Hawks"
year: 2023
paper_doi: "https://doi.org/10.1016/j.bpsc.2022.12.002"
zenodo_doi: "10.5281/zenodo.17347389"
license: "MIT"
link_to_data: "https://github.com/zwihawks/PredictingMomentaryCog"
n_participants: 122
n_time_points: 30
n_days: "10"
topics: "momentary cognition, context, stress"
sampling_scheme: "3x/day fixed time windows"
participants: "adults"
---

<div class="dataset-access-box">
<h2 class="dataset-access-title">Access Harmonized Data</h2>
<p class="dataset-access-doi"><strong>Zenodo DOI:</strong> <a href="https://doi.org/10.5281/zenodo.17347389">10.5281/zenodo.17347389</a></p>
<div class="dataset-code-grid">
<div class="dataset-code-item"><span class="dataset-code-label">R</span> <code>openesm::get_dataset("0003_hawks")</code></div>
<div class="dataset-code-item"><span class="dataset-code-label">Python</span> <code>openesm.get_dataset("0003_hawks")</code></div>
</div>
</div>

<div class="dataset-meta-grid">
<div class="dataset-meta-card">
<h2>Study Information</h2>
<ul>
<li><strong>First Author:</strong> Hawks</li>
<li><strong>Year:</strong> 2023</li>
<li><strong>Paper DOI:</strong> <a href="https://doi.org/10.1016/j.bpsc.2022.12.002">https://doi.org/10.1016/j.bpsc.2022.12.002</a></li>
<li><strong>Topics:</strong> momentary cognition, context, stress</li>
</ul>
</div>
<div class="dataset-meta-card">
<h2>Data Characteristics</h2>
<ul>
<li><strong>Participants:</strong> 122 (adults)</li>
<li><strong>Time Points:</strong> 30</li>
<li><strong>Days:</strong> 10</li>
<li><strong>Beeps per Day:</strong> 3</li>
<li><strong>Sampling Scheme:</strong> 3x/day fixed time windows</li>
<li><strong>Raw Timestamp:</strong> yes</li>
<li><strong>Implicit Missingness:</strong> yes</li>
</ul>
</div>
</div>

<div class="dataset-meta-card">
<h2>Data Availability</h2>
<ul>
<li><strong>Cross-sectional Data:</strong> unclear</li>
<li><strong>Passive Sensor Data:</strong> no</li>
<li><strong>License:</strong> MIT</li>
</ul>
<div class="dataset-links">
<p><strong>Harmonized Data (Zenodo):</strong> <a href="https://doi.org/10.5281/zenodo.17347389">10.5281/zenodo.17347389</a></p>
<p><strong>Original Source Data:</strong> <a href="https://github.com/zwihawks/PredictingMomentaryCog">https://github.com/zwihawks/PredictingMomentaryCog</a> <span class="dataset-link-note">(not harmonized, for reference only)</span></p>
<p><strong>Codebook:</strong> <a href="https://pmc.ncbi.nlm.nih.gov/articles/instance/10264553/bin/NIHMS1858073-supplement-1.pdf">https://pmc.ncbi.nlm.nih.gov/articles/instance/10264553/bin/NIHMS1858073-supplement-1.pdf</a></p>
<p><strong>Code:</strong> <a href="https://github.com/zwihawks/PredictingMomentaryCog">https://github.com/zwihawks/PredictingMomentaryCog</a></p>
</div>
</div>



## Citation

Hawks, Z. W., Strong, R., Jung, L., Beck, E. D., Passell, E. J., Grinspoon, E., Singh, S., Frumkin, M. R., Sliwinski, M., & Germine, L. T. (2023). Accurate prediction of momentary cognition from intensive longitudinal data. Biological Psychiatry: Cognitive Neuroscience and Neuroimaging, Reliability of Neurocognitive Measures for Mental Health, 8(8), 841–851. https://doi.org/10.1016/j.bpsc.2022.12.002




## Changelog

- **2026-11-30** (1.0.0) *metadata change*: Fixed incorrect license.
- **2026-10-14** (1.0.0) *metadata change*: Removed the internal coding_file field.
- **2026-04-27** (1.0.0) *metadata change*: Fix 'extraversion' typo in variable coding.
- **2025-10-14** (1.0.0) *data change*: Initial release.

## Variables

<p class="dataset-note">Linked variable names point to item-level distributional statistics on the <a href="{{< relref "/descriptives/" >}}">Descriptives</a> page.</p>

| Name | Description | Type | Answer Categories | Details | Labels | Transformation | Source | Assessment Type | Construct | Comments |
|------|-------------|------|------------------|---------|--------|----------------|--------|----------------|----------|----------|
| id | Participant ID | categorical |  |  |  |  |  | ESM |  |  |
| day | Day of study | other | 10 | Days elapsed in study |  |  |  | ESM |  |  |
| beep | Beep of the day | other |  |  |  |  |  | ESM |  |  |
| sitting_id | Study session id | numeric |  |  |  |  |  | ESM |  |  |
| interruptions | Did anything interrupt<br>you during this<br>assessment? | binary | 2 |  | 0 = no<br>1 = yes |  |  | ESM |  |  |
| [nervous]({{< relref "/descriptives/" >}}?dataset=0003&item=nervous) | Nervous | rating_scale | 5 | Indicate to what extent you felt this way right<br>before you started this survey: Nervous. | 1 = very slightly or not at all<br>2 = a little<br>3 = moderately<br>4 = quite a bit<br>5 = extremely |  | PANAS Short Form | ESM | nervousness, negative affect, affect, neuroticism, big five |  |
| [afraid]({{< relref "/descriptives/" >}}?dataset=0003&item=afraid) | Afraid | rating_scale | 5 | Indicate to what extent you felt this way right<br>before you started this survey: Afraid | 1 = very slightly or not at all<br>2 = a little<br>3 = moderately<br>4 = quite a bit<br>5 = extremely |  | PANAS Short Form | ESM | fear, negative affect, affect, neuroticism, big five |  |
| [enthusiastic]({{< relref "/descriptives/" >}}?dataset=0003&item=enthusiastic) | Enthusiastic | rating_scale | 5 | Indicate to what extent you felt this way right<br>before you started this survey: Enthusiastic | 1 = very slightly or not at all<br>2 = a little<br>3 = moderately<br>4 = quite a bit<br>5 = extremely |  | PANAS Short Form | ESM | enthusiasm, positive affect, affect, extraversion, big five |  |
| [distressed]({{< relref "/descriptives/" >}}?dataset=0003&item=distressed) | Distressed | rating_scale | 5 | Indicate to what extent you felt this way right<br>before you started this survey: Distressed | 1 = very slightly or not at all<br>2 = a little<br>3 = moderately<br>4 = quite a bit<br>5 = extremely |  | PANAS Short Form | ESM | distress, negative affect, affect |  |
| [excited]({{< relref "/descriptives/" >}}?dataset=0003&item=excited) | Excited | rating_scale | 5 | Indicate to what extent you felt this way right<br>before you started this survey: Excited | 1 = very slightly or not at all<br>2 = a little<br>3 = moderately<br>4 = quite a bit<br>5 = extremely |  | PANAS Short Form | ESM | excitement, positive affect, affect, extraversion, big five |  |
| [scared]({{< relref "/descriptives/" >}}?dataset=0003&item=scared) | Scared | rating_scale | 5 | Indicate to what extent you felt this way right<br>before you started this survey: Scared | 1 = very slightly or not at all<br>2 = a little<br>3 = moderately<br>4 = quite a bit<br>5 = extremely |  | PANAS Short Form | ESM | fear, negative affect, affect, neuroticism, big five |  |
| [upset]({{< relref "/descriptives/" >}}?dataset=0003&item=upset) | Upset | rating_scale | 5 | Indicate to what extent you felt this way right<br>before you started this survey: Upset | 1 = very slightly or not at all<br>2 = a little<br>3 = moderately<br>4 = quite a bit<br>5 = extremely |  | PANAS Short Form | ESM | upset, negative affect, affect, neuroticism, big five |  |
| [alert]({{< relref "/descriptives/" >}}?dataset=0003&item=alert) | Alert | rating_scale | 5 | Indicate to what extent you felt this way right<br>before you started this survey: Alert | 1 = very slightly or not at all<br>2 = a little<br>3 = moderately<br>4 = quite a bit<br>5 = extremely |  | PANAS Short Form | ESM | alertness, positive affect, affect, extraversion, big five |  |
| [determined]({{< relref "/descriptives/" >}}?dataset=0003&item=determined) | Determined | rating_scale | 5 | Indicate to what extent you felt this way right<br>before you started this survey: Determined | 1 = very slightly or not at all<br>2 = a little<br>3 = moderately<br>4 = quite a bit<br>5 = extremely |  | PANAS Short Form | ESM | determination, positive affect, affect |  |
| [inspired]({{< relref "/descriptives/" >}}?dataset=0003&item=inspired) | Inspired | rating_scale | 5 | Indicate to what extent you felt this way right<br>before you started this survey: Inspired | 1 = very slightly or not at all<br>2 = a little<br>3 = moderately<br>4 = quite a bit<br>5 = extremely |  | PANAS Short Form | ESM | inspiration, positive affect, affect |  |
| [depressed]({{< relref "/descriptives/" >}}?dataset=0003&item=depressed) | Depressed | rating_scale | 5 | Since the last survey, how often have you felt depressed? | 1 = none of the time<br>2 = a little of the time<br>3 = some of the time<br>4 = most of the time<br>5 = all the time |  | Anxiety & Depression Scale | ESM | depression, negative affect, affect, neuroticism, big five, psychopathology |  |
| [restless_or_fidgety]({{< relref "/descriptives/" >}}?dataset=0003&item=restless_or_fidgety) | Restless or fidgety | rating_scale | 5 | Since the last survey, how often have you felt restless or fidgety? | 1 = none of the time<br>2 = a little of the time<br>3 = some of the time<br>4 = most of the time<br>5 = all the time |  | Anxiety & Depression Scale | ESM | restlessness, fidgety, anxiety, negative affect, affect, psychopathology |  |
| [sadness_extreme]({{< relref "/descriptives/" >}}?dataset=0003&item=sadness_extreme) | So sad that nothing could cheer you up | rating_scale | 5 | Since the last survey, how often have you felt so sad that nothing could cheer you up? | 1 = none of the time<br>2 = a little of the time<br>3 = some of the time<br>4 = most of the time<br>5 = all the time |  | Anxiety & Depression Scale | ESM | sadness, depression, psychopathology, negative affect, affect |  |
| [worried]({{< relref "/descriptives/" >}}?dataset=0003&item=worried) | Worried | rating_scale | 5 | Since the last survey, how often have you felt worried? | 1 = none of the time<br>2 = a little of the time<br>3 = some of the time<br>4 = most of the time<br>5 = all the time |  | Anxiety & Depression Scale | ESM | worry, anxiety, psychopathology, negative affect, affect, neuroticism, big five |  |
| [hopeless]({{< relref "/descriptives/" >}}?dataset=0003&item=hopeless) | Hopeless | rating_scale | 5 | Since the last survey, how often have you felt hopeless? | 1 = none of the time<br>2 = a little of the time<br>3 = some of the time<br>4 = most of the time<br>5 = all the time |  | Anxiety & Depression Scale | ESM | hopelessness, depression, psychopathology |  |
| [irritated]({{< relref "/descriptives/" >}}?dataset=0003&item=irritated) | Irritated | rating_scale | 5 | Since the last survey, how often have you felt irritated? | 1 = none of the time<br>2 = a little of the time<br>3 = some of the time<br>4 = most of the time<br>5 = all the time |  | Anxiety & Depression Scale | ESM | irritability, anxiety, psychopathology, negative affect, affect |  |
| [effort_everything]({{< relref "/descriptives/" >}}?dataset=0003&item=effort_everything) | That everything was an effort | rating_scale | 5 | Since the last survey, how often have you felt that everything was an effort? | 1 = none of the time<br>2 = a little of the time<br>3 = some of the time<br>4 = most of the time<br>5 = all the time |  | Anxiety & Depression Scale | ESM | depression, psychopathology |  |
| [argument_stress]({{< relref "/descriptives/" >}}?dataset=0003&item=argument_stress) | Stressfulness of argument | rating_scale | 5 | Since the last survey, did you have an argument or disagreement with someone?<br>If yes, how stressul was this experience? | 1 = not endorsed<br>2 = not at all stressful<br>3 = a little bit stressful<br>4 = somewhat stressful<br>5 = very stressful |  | Daily Inventory of Stressful Events | ESM | negative event, social conflict, stress, social interaction |  |
| [let_pass_stress]({{< relref "/descriptives/" >}}?dataset=0003&item=let_pass_stress) | Stressfulness of letting something pass | rating_scale | 5 | Since the last survey, did anything else happen that you could have argued or disagreed about, but you let it pass?<br>If yes, how stressul was this experience? | 1 = not endorsed<br>2 = not at all stressful<br>3 = a little bit stressful<br>4 = somewhat stressful<br>5 = very stressful |  | Daily Inventory of Stressful Events | ESM | negative event, letting go,  stress, self-regulation |  |
| [friend_relative_stress]({{< relref "/descriptives/" >}}?dataset=0003&item=friend_relative_stress) | Stressfulness of something happening to a friend/relative | rating_scale | 5 | Since the last survey, did anything happen to a close friend or relative that turned out to be stressful for you?<br>If yes, how stressul was this experience? | 1 = not endorsed<br>2 = not at all stressful<br>3 = a little bit stressful<br>4 = somewhat stressful<br>5 = very stressful |  | Daily Inventory of Stressful Events | ESM | negative event, stress,  relationship |  |
| [health_stress]({{< relref "/descriptives/" >}}?dataset=0003&item=health_stress) | Stressfulness of personal health even | rating_scale | 5 | Since the last survey, did anything stressful happen regarding your personal health?<br>If yes, how stressul was this experience? | 1 = not endorsed<br>2 = not at all stressful<br>3 = a little bit stressful<br>4 = somewhat stressful<br>5 = very stressful |  | Daily Inventory of Stressful Events | ESM | negative event, stress, physical health |  |
| [other_stress]({{< relref "/descriptives/" >}}?dataset=0003&item=other_stress) | Stressfulness of any other event | rating_scale | 5 | Since the last survey, did anything else happen that most people would consider stressful?<br>If yes, how stressul was this experience? | 1 = not endorsed<br>2 = not at all stressful<br>3 = a little bit stressful<br>4 = somewhat stressful<br>5 = very stressful |  | Daily Inventory of Stressful Events | ESM | negative event, stress |  |
| [covid_stress]({{< relref "/descriptives/" >}}?dataset=0003&item=covid_stress) | Stressfulness of thinking about COVID-19 | rating_scale | 5 | Since the last survey, how much time did you spend thinking about coronavirus/COVID-19?<br>If yes, how stressul was this experience? | 1 = not endorsed<br>2 = not at all stressful<br>3 = a little bit stressful<br>4 = somewhat stressful<br>5 = very stressful |  | Daily Inventory of Stressful Events | ESM | covid, stress, cognition |  |
| [socialfunc_interactions]({{< relref "/descriptives/" >}}?dataset=0003&item=socialfunc_interactions) | Number of social interactions | rating_scale | 4 | Since the last survey, about how many times did you talk or communicate with someone<br>else? | 1 = 0 interactions<br>2 = 1 interaction<br>3 = 2 or 3 interactions<br>4 = 4 or more interactions |  | Social Functioning Scale | ESM | communication, social functioning, social interaction |  |
| [alert_sleepiness]({{< relref "/descriptives/" >}}?dataset=0003&item=alert_sleepiness) | Sleepiness | rating_scale | 9 | Please indicate your sleepiness during the 5 minutes before this<br>survey by choosing the appropriate description. | 1 = extemely alert<br>9 = very sleepy, great effort to keep awake, fighting sleep |  |  | ESM | sleepiness, alertness, negative affect, affect |  |
| [going_on]({{< relref "/descriptives/" >}}?dataset=0003&item=going_on) | A lot going on | rating_scale | 4 | There is a lot going on<br>around me right now | 1 = not at all true<br>2 = a little bit true<br>3 = somewhat true<br>4 = very true |  |  | ESM | busyiness, situational demands, context |  |
| [concentrating]({{< relref "/descriptives/" >}}?dataset=0003&item=concentrating) | Troubles concentrating | rating_scale | 4 | I am having trouble concentrating right now. | 1 = not at all true<br>2 = a little bit true<br>3 = somewhat true<br>4 = very true |  |  | ESM | concentration, executive functioning, attention |  |
| [noisy]({{< relref "/descriptives/" >}}?dataset=0003&item=noisy) | Noisy context | rating_scale | 4 | I am in a very noisy place right now. | 1 = not at all true<br>2 = a little bit true<br>3 = somewhat true<br>4 = very true |  |  | ESM | noisiness, context |  |
| [finish]({{< relref "/descriptives/" >}}?dataset=0003&item=finish) | Failing to finish things | rating_scale | 5 | To what extent are you currently having difficulty with following through on instructions and failing to finish things? | 1 = not having difficulty at all<br>5 = extreme difficulty |  |  | ESM | task completion, executive functioning, self-regulation |  |
| [organization]({{< relref "/descriptives/" >}}?dataset=0003&item=organization) | Difficulty with organization | rating_scale | 5 | To what extent are you currently having difficulty with organization? | 1 = not having difficulty at all<br>5 = extreme difficulty |  |  | ESM | organization, executive functioning |  |
| [mentaleffort]({{< relref "/descriptives/" >}}?dataset=0003&item=mentaleffort) | Avoiding, disliking, reluctantly doing things that require a lot of mental effort | rating_scale | 5 | To what extent are you currently having difficulty with avoiding, disliking, or reluctantly doing things that require a lot of mental effort? | 1 = not having difficulty at all<br>5 = extreme difficulty |  |  | ESM | mental effort avoidance, executive functioning, self-regulation |  |
| [forgetful]({{< relref "/descriptives/" >}}?dataset=0003&item=forgetful) | Forgetful | rating_scale | 5 | To what extent are you currently having difficulty with being forgetful? | 1 = not having difficulty at all<br>5 = extreme difficulty |  |  | ESM | forgefulness, attention, cognitive functioning |  |
| [fidgeting]({{< relref "/descriptives/" >}}?dataset=0003&item=fidgeting) | Fidgeting | rating_scale | 5 | To what extent are you currently having difficulty fidgeting with your hands or feet or squirming in seat? | 1 = not having difficulty at all<br>5 = extreme difficulty |  |  | ESM | fidgeting, motor control, executive functioning |  |
| [motor]({{< relref "/descriptives/" >}}?dataset=0003&item=motor) | Acting as if driven by a motor | rating_scale | 5 | To what extent are you currently having difficulty with feeling “on the go” or acting as if you are “driven by a motor”? | 1 = not having difficulty at all<br>5 = extreme difficulty |  |  | ESM | hyperactivity, executive functioning |  |
| study_time | Time assessment was completed | numeric |  | 24 hour clock in local time zone |  |  |  | ESM |  |  |
| sleep_duration | Typical sleep duration | numeric |  | Time between typical bed and wake up time |  |  |  | ESM | sleep duration, sleep |  |
| social_functioning_composite | Social functioning composite score | numeric | 8 | Mean of three social functioning items on a 0-7 scale |  |  |  | ESM | social functioning, social interaction |  |
| ds_median_r_tc | Digit-Symbol Matching (DS) | numeric |  | Median reaction time on correct responses of Digit-Symbol Matching |  |  | Digit-Symbol Matching (DS) | ESM | reaction time, cognitive functioning |  |
| [test_position]({{< relref "/descriptives/" >}}?dataset=0003&item=test_position) | Position of test within battery | rating_scale | 4 |  |  |  |  | ESM |  |  |
| crt_median_r_tc | Choice Reaction Time (CRT) | numeric |  | Median reaction time on correct responses for Choice Reaction Time (CRT) |  |  | Choice Reaction Time (CRT) | ESM | reaction time, cognitive functioning |  |
| gcpt_dprime | Gradual Onset Continuous Performance Test (GCPT) | numeric |  | Accuracy computed as d-prime for Gradual Onset Continuous Performance Test (GCPT) |  |  | Gradual Onset Continuous Performance Test (GCPT) | ESM | cognitive functioning |  |
| mot_percent_correct | Multiple Object Tracking (MOT) | numeric |  | Proportion of correct targets in Multiple Object Tracking (MOT) task |  |  | Multiple Object Tracking (MOT) | ESM | cognitive functioning |  |
