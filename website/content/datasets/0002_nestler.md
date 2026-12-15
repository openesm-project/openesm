---
title: "Nestler (2022)"
date: 2026-12-09
draft: false
description: "Experience sampling (ESM) dataset by Nestler (2022) on personality, affect, motivation: 85 participants (Adults residing in Leipzig (Germany) and surrounding areas), 82 time points over 82 days, sampled 1x/day unclear schedule. Harmonized and openly available via openESM."
dataset_id: "0002_nestler"
dataset_version: "2.0.0"
date_modified: "2026-12-09"
first_author: "Nestler"
year: 2022
paper_doi: "https://doi.org/10.1007/s11336-021-09787-w"
zenodo_doi: "10.5281/zenodo.17347328"
license: "CC BY-NC 4.0"
link_to_data: "https://osf.io/gmz7e"
n_participants: 85
n_time_points: 82
n_days: "82"
topics: "personality, affect, motivation"
sampling_scheme: "1x/day unclear schedule"
participants: "Adults residing in Leipzig (Germany) and surrounding areas"
---

<div class="dataset-access-box">
<h2 class="dataset-access-title">Access Harmonized Data</h2>
<p class="dataset-access-doi"><strong>Zenodo DOI:</strong> <a href="https://doi.org/10.5281/zenodo.17347328">10.5281/zenodo.17347328</a></p>
<div class="dataset-code-grid">
<div class="dataset-code-item"><span class="dataset-code-label">R</span> <code>openesm::get_dataset("0002_nestler")</code></div>
<div class="dataset-code-item"><span class="dataset-code-label">Python</span> <code>openesm.get_dataset("0002_nestler")</code></div>
</div>
</div>

<div class="dataset-meta-grid">
<div class="dataset-meta-card">
<h2>Study Information</h2>
<ul>
<li><strong>First Author:</strong> Nestler</li>
<li><strong>Year:</strong> 2022</li>
<li><strong>Paper DOI:</strong> <a href="https://doi.org/10.1007/s11336-021-09787-w">https://doi.org/10.1007/s11336-021-09787-w</a></li>
<li><strong>Topics:</strong> personality, affect, motivation</li>
</ul>
</div>
<div class="dataset-meta-card">
<h2>Data Characteristics</h2>
<ul>
<li><strong>Participants:</strong> 85 (Adults residing in Leipzig (Germany) and surrounding areas)</li>
<li><strong>Time Points:</strong> 82</li>
<li><strong>Days:</strong> 82</li>
<li><strong>Beeps per Day:</strong> 1</li>
<li><strong>Sampling Scheme:</strong> 1x/day unclear schedule</li>
<li><strong>Raw Timestamp:</strong> no</li>
<li><strong>Implicit Missingness:</strong> yes</li>
</ul>
</div>
</div>

<div class="dataset-meta-card">
<h2>Data Availability</h2>
<ul>
<li><strong>Cross-sectional Data:</strong> yes</li>
<li><strong>Passive Sensor Data:</strong> no</li>
<li><strong>License:</strong> CC BY-NC 4.0</li>
</ul>
<div class="dataset-links">
<p><strong>Harmonized Data (Zenodo):</strong> <a href="https://doi.org/10.5281/zenodo.17347328">10.5281/zenodo.17347328</a></p>
<p><strong>Original Source Data:</strong> <a href="https://osf.io/gmz7e">https://osf.io/gmz7e</a> <span class="dataset-link-note">(not harmonized, for reference only)</span></p>
<p><strong>Codebook:</strong> <a href="https://osf.io/wjysp/?view_only=cb2bf9adeef14eb488d228ffe2141699">https://osf.io/wjysp/?view_only=cb2bf9adeef14eb488d228ffe2141699</a></p>
<p><strong>Code:</strong> <a href="https://osf.io/53scf/">https://osf.io/53scf/</a></p>
</div>
</div>

## Additional Comments

part of the FLIP study


## Citation

Nestler, S., & Humberg, S. (2022). A lasso and a regression tree mixed-effect model with random effects for the level, the residual variance, and the autocorrelation. Psychometrika, 87(2), 506–532. https://doi.org/10.1007/s11336-021-09787-w




## Changelog

- **2026-12-09** (2.0.0) *metadata change*: Updated sample description
- **2026-10-14** (2.0.0) *metadata change*: Removed the internal coding_file field.
- **2026-09-25** (2.0.0) *data change*: Removal of uncleaned static data pending privacy review.
- **2026-04-27** (1.0.0) *metadata change*: Change Likert variables from 'numeric' to 'rating_scale'.
- **2025-10-14** (1.0.0) *data change*: Initial release.

## Variables

<p class="dataset-note">Linked variable names point to item-level distributional statistics on the <a href="{{< relref "/descriptives/" >}}">Descriptives</a> page.</p>

| Name | Description | Type | Answer Categories | Details | Labels | Transformation | Source | Assessment Type | Construct | Comments |
|------|-------------|------|------------------|---------|--------|----------------|--------|----------------|----------|----------|
| id | Participant ID | categorical |  |  |  |  |  | Daily |  |  |
| day | Day of study | other |  |  |  |  |  | Daily |  |  |
| beep | Beep of the day | other |  |  |  |  |  | Daily |  |  |
| [sociable]({{< relref "/descriptives/" >}}?dataset=0002&item=sociable) | Sociable | rating_scale | 6 | Today I was sociable | 1 = not at all<br>6 = extremely | grand-mean centered |  | Daily | sociability, extraversion, big five |  |
| [creative]({{< relref "/descriptives/" >}}?dataset=0002&item=creative) | Creative | rating_scale | 6 | Today I was creative | 1 = not at all<br>6 = extremely | grand-mean centered |  | Daily | creativity, openness, big five |  |
| [friendly]({{< relref "/descriptives/" >}}?dataset=0002&item=friendly) | Friendly | rating_scale | 6 | Today I was friendly | 1 = not at all<br>6 = extremely | grand-mean centered |  | Daily | friendliness, agreeableness, big five |  |
| [organised]({{< relref "/descriptives/" >}}?dataset=0002&item=organised) | Organised | rating_scale | 6 | Today I was organised | 1 = not at all<br>6 = extremely | grand-mean centered |  | Daily | organisation, conscientiousness, big five |  |
| [self_esteem]({{< relref "/descriptives/" >}}?dataset=0002&item=self_esteem) | Satisfied with myself | rating_scale | 6 | Today I was satisfied with myself | 1 = not at all<br>6 = extremely | grand-mean centered | Rosenberg Self-Esteem Scale | Daily | self-esteem, self-concept |  |
| weekday | Day of the week | numeric |  |  |  |  |  | Daily |  |  |
| temp | Temperature | numeric |  |  |  |  |  | Daily |  |  |
| rain | Precipitation Rainfall | numeric |  |  |  |  |  | Daily |  |  |
| [nervous]({{< relref "/descriptives/" >}}?dataset=0002&item=nervous) | Nervous | rating_scale | 6 | Today I was nervous | 1 = not at all<br>6 = extremely | grand-mean centered |  | Daily | nervousness, negative affect, affect, neuroticism, big five |  |
