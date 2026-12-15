---
title: "Schmitz (2021)"
date: 2026-12-15
draft: false
description: "Experience sampling (ESM) dataset by Schmitz (2021) on mood, experimental study, facial affect, distrust: 42 participants (healthy adult women, recruited in Mannheim, Germany), 42 time points over 7 days, sampled 6x/day pseudo-randomized schedule, six intervals with random prompts and at least one hour between prompts. Harmonized and openly available via openESM."
dataset_id: "0074_schmitz"
dataset_version: "1.0.0"
date_modified: ""
first_author: "Schmitz"
year: 2021
paper_doi: "https://doi.org/10.1080/02699931.2021.1952933"
zenodo_doi: "10.5281/zenodo.25228866"
license: "CC-BY 4.0"
link_to_data: "https://osf.io/zfsd9/"
n_participants: 42
n_time_points: 42
n_days: "7"
topics: "mood, experimental study, facial affect, distrust"
sampling_scheme: "6x/day pseudo-randomized schedule, six intervals with random prompts and at least one hour between prompts"
participants: "healthy adult women, recruited in Mannheim, Germany"
---

<div class="dataset-access-box">
<h2 class="dataset-access-title">Access Harmonized Data</h2>
<p class="dataset-access-doi"><strong>Zenodo DOI:</strong> <a href="https://doi.org/10.5281/zenodo.25228866">10.5281/zenodo.25228866</a></p>
<div class="dataset-code-grid">
<div class="dataset-code-item"><span class="dataset-code-label">R</span> <code>openesm::get_dataset("0074_schmitz")</code></div>
<div class="dataset-code-item"><span class="dataset-code-label">Python</span> <code>openesm.get_dataset("0074_schmitz")</code></div>
</div>
</div>

<div class="dataset-meta-grid">
<div class="dataset-meta-card">
<h2>Study Information</h2>
<ul>
<li><strong>First Author:</strong> Schmitz</li>
<li><strong>Year:</strong> 2021</li>
<li><strong>Paper DOI:</strong> <a href="https://doi.org/10.1080/02699931.2021.1952933">https://doi.org/10.1080/02699931.2021.1952933</a></li>
<li><strong>Topics:</strong> mood, experimental study, facial affect, distrust</li>
</ul>
</div>
<div class="dataset-meta-card">
<h2>Data Characteristics</h2>
<ul>
<li><strong>Participants:</strong> 42 (healthy adult women, recruited in Mannheim, Germany)</li>
<li><strong>Time Points:</strong> 42</li>
<li><strong>Days:</strong> 7</li>
<li><strong>Beeps per Day:</strong> 6</li>
<li><strong>Sampling Scheme:</strong> 6x/day pseudo-randomized schedule, six intervals with random prompts and at least one hour between prompts</li>
<li><strong>Raw Timestamp:</strong> yes</li>
<li><strong>Implicit Missingness:</strong> yes</li>
</ul>
</div>
</div>

<div class="dataset-meta-card">
<h2>Data Availability</h2>
<ul>
<li><strong>Cross-sectional Data:</strong> no</li>
<li><strong>Passive Sensor Data:</strong> no</li>
<li><strong>License:</strong> CC-BY 4.0</li>
</ul>
<div class="dataset-links">
<p><strong>Harmonized Data (Zenodo):</strong> <a href="https://doi.org/10.5281/zenodo.25228866">10.5281/zenodo.25228866</a></p>
<p><strong>Original Source Data:</strong> <a href="https://osf.io/zfsd9/">https://osf.io/zfsd9/</a> <span class="dataset-link-note">(not harmonized, for reference only)</span></p>

<p><strong>Code:</strong> <a href="https://osf.io/8n9yx">https://osf.io/8n9yx</a></p>
</div>
</div>

## Additional Comments

involves experimental tasks described more closely in the paper and the additional online materials; intrusion items removed as not included in codebook and lack of variance; each beep contains multiple trials of the experimental task, so id, day and beep repeat


## Citation

Schmitz, S. E., Hepp, J., Lane, S. P., & Niedtfeld, I. (2021). The effect of momentary mood on appraisal of facial affect and distrust: an experimental approach using ambulatory assessment. Cognition and Emotion, 35(7), 1423–1430. https://doi.org/10.1080/02699931.2021.1952933




## Changelog

No changes yet.

## Variables

| Name | Description | Type | Answer Categories | Details | Labels | Transformation | Source | Assessment Type | Construct | Comments |
|------|-------------|------|------------------|---------|--------|----------------|--------|----------------|----------|----------|
| id | Participant ID | categorical |  |  |  |  |  | ESM |  |  |
| counter | Prompt counter | other |  |  |  |  |  | ESM |  |  |
| day | Day of study | other |  | 1-7 |  |  |  | ESM |  |  |
| beep | Beep of the day | other |  | 1-6 |  |  |  | ESM |  |  |
| trigger_date | Date the prompt was triggered | Date |  | YYYY-MM-DD |  |  |  | ESM |  |  |
| trigger_time | Time the prompt was triggered | time |  | HH:MM:SS |  |  |  | ESM |  |  |
| form_start_time | Start time of the diary entry | time |  | HH:MM:SS |  |  |  | ESM |  |  |
| form_finish_time | End time of the diary entry | time |  | HH:MM:SS |  |  |  | ESM |  |  |
| duration | Duration of the diary entry (questionnaires only) | numeric |  | Codebook unit: SS (M.MM minutes) |  |  |  | ESM |  |  |
| duration_sec | Duration of the diary entry (questionnaires only) in seconds | numeric |  | In seconds |  |  |  | ESM |  |  |
| dss_mean | Dissociation | rating_scale | 10 | Dissociative symptoms in the present moment: depersonalization, derealization, somatoform dissociation, analgesia (one item each) | 0 = not at all<br>9 = very strongly | mean-scored: mean of the four DSS-4 items | Dissociation Tension Scale (DSS-4; Stiglmayr et al., 2009) | ESM | dissociation, depersonalization, derealization | Exact item wording not available; scale described in Schmitz et al. (2023), https://doi.org/10.1002/jts.22951 |
| stimulus | Stimulus name | categorical |  |  |  |  | Dynamic FACES database | ESM |  |  |
| item | Stimulus number | categorical |  |  |  |  | Dynamic FACES database | ESM |  |  |
| sex_stimulus | Sex of the stimulus face | categorical |  |  | m = male<br>f = female |  | Dynamic FACES database | ESM |  |  |
| emotion_stimulus | Emotion shown by the stimulus face | categorical | 5 |  | s = sadness<br>a = anger<br>d = disgust<br>f = fear<br>h = happiness |  | Dynamic FACES database | ESM |  |  |
| intensity | Intensity of the emotional expression of the stimulus | numeric |  |  | 1 = neutral<br>10 = full emotional expression |  | Dynamic FACES database | ESM |  |  |
| valence_neg | Stimulus has negative valence | binary |  |  | 0 = positive<br>1 = negative |  | Dynamic FACES database | ESM |  |  |
| trial | Trial number within prompt | other |  | 1-20 |  |  |  | ESM |  |  |
| form_start_time_ep_hms | Start time of the emotion processing block | time |  | App timestamp at the beginning of the emotion processing block (format: HHh MMm SSs) |  | Parsed from form_start_time |  | ESM |  |  |
| form_finish_time_ep_hms | End time of the emotion processing block | time |  | App timestamp at the end of the emotion processing block (format: HHh MMm SSs) |  | Parsed from form_finish_time |  | ESM |  |  |
| durat_ep_hms | Duration of the emotion processing block (time difference) | other |  | Time difference in hours, minutes and seconds |  | Computed as form_finish_time_ep_hms - form_start_time_ep_hms |  | ESM |  |  |
| durat_ep | Duration of the emotion processing block (duration object) | other |  | lubridate duration, e.g. '156s (~2.6 minutes)' |  | Converted from durat_ep_hms to a duration |  | ESM |  |  |
| durat_ep_sec | Duration of the emotion processing block in seconds | numeric |  | In seconds |  | Converted from durat_ep to seconds |  | ESM |  |  |
| triggernew | Time the prompt was triggered (clock time) | time |  | HH:MM:SS |  | Parsed from trigger_time |  | ESM |  |  |
| testtime | Time since start of the sampling window (time difference) | other |  | Time difference between 08:00:00 and the trigger time of the prompt (hms) |  | Computed as triggernew - 08:00:00 |  | ESM |  |  |
| time_since_sampling | Time since start of the sampling window (duration object) | other |  | Time since the fixed sampling start (08:00:00) |  | Converted from testtime to a duration |  | ESM |  |  |
| bipolar_intensity_stimulus | Bipolar intensity of the stimulus | numeric |  | Intensity of the facial expression on a bipolar scale: negative values for negative-valence stimuli, positive values for positive-valence stimuli, 0 = neutral |  | intensity * -1 for negative stimuli (valence_neg = 1), otherwise intensity |  | ESM |  |  |
| bipolar_intensity_stimulus_rescaled | Bipolar intensity of the stimulus, rescaled | numeric |  | -9 = full negative expression, 0 = neutral, +9 = full positive expression |  | bipolar_intensity_stimulus - 1 for positive values, bipolar_intensity_stimulus + 1 for zero or negative values |  | ESM |  |  |
| rating | Rating of the emotion shown by the stimulus face | rating_scale | 7 | How is the person feeling? | 0 = very negative emotion<br>3 = neutral<br>6 = very positive emotion |  |  | ESM | emotion recognition, social cognition | Item wording translated from German |
| money_rating | Expected amount of money the person would take | rating_scale | 11 | What do you think: how much money would this person take from your 50€? | 0 = 0€<br>5 = 5€<br>10 = 10€<br>15 = 15€<br>20 = 20€<br>25 = 25€<br>30 = 30€<br>35 = 35€<br>40 = 40€<br>45 = 45€<br>50 = 50€ |  |  | ESM | distrust, trust, social cognition | Item wording translated from German |
| trustworthy | Trustworthiness of the stimulus face | numeric |  | -3 SD = low, 0 SD = medium, +3 SD = high trustworthiness |  |  | Todorov faces | ESM |  |  |
| mood | Momentary mood | rating_scale | 7 | How do you feel at this moment? | 0 = unwell / discontent / tense / agitated<br>6 = well / content / relaxed / calm | mean-scored: mean of four bipolar items (valence: unwell-well, discontent-content; calmness: tense-relaxed, agitated-calm) | Multidimensional Mood Questionnaire (MDBF), short bipolar version | ESM | mood, valence, calmness, affect | Item wording translated from German |
| weekday | Weekday of the prompt | categorical | 7 |  | 1 = Sunday<br>2 = Monday<br>3 = Tuesday<br>4 = Wednesday<br>5 = Thursday<br>6 = Friday<br>7 = Saturday |  |  | ESM |  |  |
| weekend | Prompt on a weekend day | binary |  |  | 0 = no<br>1 = yes |  |  | ESM |  |  |
| time_of_day | Time of day of the prompt in minutes since 08:00 | numeric |  | Minutes elapsed since 08:00:00 (08:00 = 0) |  | Minutes since 08:00, computed from the trigger time |  | ESM |  |  |
