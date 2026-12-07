---
layout: default
title: Secrets
section: secrets
help: Explore hidden and unused features.
---

# Secrets

This section will document cheats, hidden features, unused content and unresolved discoveries. Findings will distinguish confirmed behaviour from open questions.

## Rare Taxi spoiler

The [YXS10 Taxi]({{ "/cars/132.html" | relative_url }}) can appear with a rear spoiler in the US Dreamcast release (T40211N V1.002). Each fresh taxi starts at style 0. A successful relocation advances that taxi’s own counter. The spoiler appears at **style 98**, and the next successful relocation wraps the counter to 0.

[![YXS10 Taxi in traffic style 98, with its rear spoiler visible]({{ "/assets/traffic-variants/traffic-132-style-98.png" | relative_url }})]({{ "/assets/traffic-variants/traffic-132-style-98.png" | relative_url }})

*Native port road capture with style 98 selected.*

The counter belongs to the live traffic task. An in-memory replay snapshot can restore it, and the recovered normal VMU save path has no identified field for it.

A native-port Free Run test on C1 Inner observed one taxi advance naturally from 0 to 98 and submit the spoiler attachment for the main camera. A matching Dreamcast-to-port timing comparison and a screenshot of a natural encounter remain outstanding.

See [traffic appearance cycles]({{ "/game-details.html#traffic-appearance-cycles" | relative_url }}) for the shared traffic rules.
