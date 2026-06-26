# TIBOX

### Repo for the TIBOX framework developed as part of master thesis in data science.

Newest iteration of TIBOX framework, TIBOX_NER, implements named entity recognition for enhanced semantic capabilities.

---

## Title
### Thinking Inside the Box - Specialized textbox detection across video formats using fine-tuned object detection frameworks

---

## Abstract

Gathering metadata about on-screen participants across video archives spanning multiple decades presents a significant financial and operational challenge for public broadcasters. This thesis evaluates the viability of a two-stage machine learning framework, TIBOX (Thinking Inside the Box), designed to autonomously detect, track, and index textboxes containing on-screen participant information. The pipeline utilizes a lightweight object detector fine-tuned specifically for high visual sensitivity, simplifying the task for a downstream optical character recognition (OCR) engine and time-based data cleaning by isolating the process to targeted screen coordinates with relevant text content. TIBOX was validated against a production-simulated test composed of television shows spanning various decades, genres, and graphical styles.

TIBOX achieved balanced performance, heavily suppressing tens of thousands of irrelevant background text insertions that otherwise caused a total precision collapse in a naive OCR baseline, while demonstrating significantly stronger domain generalization than alternative textbox detection models from existing literature. However, an inherent lack of semantic comprehension is currently the primary precision bottleneck, rendering the system incapable of contextually differentiating between metadata types such as names, titles, or locations.

While commercial cloud-based models establish the upper performance boundary for semantic text discrimination, scaling them across an institutional catalog, such as the 550,000-hour archive maintained by the Danish Broadcasting Corporation (DR), presents a prohibitive financial barrier. Operating at zero transaction cost, the developed architecture demonstrates that a specialized, local computer vision pipeline functions as a highly practical, cost-effective coarse filter. By structurally containing noise at the graphic layer, the framework prepares structured metadata optimized for efficient archive verification.
