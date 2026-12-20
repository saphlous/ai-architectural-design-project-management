# Trust and Verification in AI-Assisted Architectural Design and Project Management

An exploratory study of two anonymized cases and a lifecycle management framework

**Working paper · v1.1 · December 2026 · English edition**

[Chinese edition](../README.md) · [Recommended citation](#recommended-citation) · [v1.1 release](https://github.com/saphlous/ai-architectural-design-project-management/releases/tag/v1.1) · [v1.0 archive](https://github.com/saphlous/ai-architectural-design-project-management/releases/tag/v1.0)

**Contents**

[Abstract](#abstract) · [Introduction](#1-introduction) · [Related work](#2-related-work) · [Study design and materials](#3-study-design-and-materials) · [Case findings](#4-case-findings) · [Discussion](#5-discussion) · [Lifecycle management framework](#6-lifecycle-management-framework) · [Conclusions](#7-conclusions)

[Model-to-CAD handover](#47-model-to-cad-handover-and-drawing-checks) · [Landmark sightline](#48-second-floor-landmark-sightline-and-image-review) · [Structural checks](#49-structural-report-comparison-and-independent-checks) · [Consultant handover](#63-consultant-handover-and-accountability)

[Client acceptance checklist](#appendix-a-client-acceptance-checklist) · [Case and change record template](#appendix-b-case-and-change-record-template) · [Case sources](#case-sources) · [Data availability](#data-availability) · [References](#references)

## Abstract

Artificial intelligence (AI) can accelerate the production of design options, models, and drawings. Project teams still need to assess which outputs can support design decisions, professional approval, and downstream delivery. This paper examines internal records from two building projects in the United Arab Emirates. Using individual design and management events as the unit of analysis, it compares the inputs, the role of each tool, the results of review, the status of each issue, and the limits of the evidence. UAE Project 1 provides evidence on vehicle clearance, multidisciplinary coordination, and draft technical documentation. UAE Project 2 provides a contrast through façade studies, spatial experience, and handovers between models and visualizations.

The cases show how AI can work with parametric scripts, building information modeling (BIM), and analysis tools to support reviewable comparisons and engineering checks when the geometry, rules, and baseline are defined. Follow-up records from UAE Project 1 extend the evidence to deliverables prepared for consultant review. They cover handover from the model to CAD, the review of a second-floor sightline to a landmark, and independent checks of structural calculations. The backyard case in Project 2 provides a comparison through site modeling and checks on views from neighboring buildings. The paper proposes defining the role of AI for each task, controlling revisions, and recording what consultants receive and who signs off on it. Client acceptance, model or mock-up verification, and post-occupancy experience each require their own evidence. Given the scope of the cases and the available labor and field records, the findings concern review methods and their conditions of use.

**Keywords** — architectural design, project management, generative AI, building information modeling, information management, post-occupancy evaluation

## 1 Introduction

A single deliverable on a building project may serve several purposes. A concept image can help a client discuss the desired character of a space. A dimensioned model can help consultants coordinate their work. Formally approved technical documents can then enter the relevant procurement or construction process. AI can support all three kinds of task. Even when a project can generate dozens of options quickly, decisions about which model governs, who reviews it, and when it may be issued can still hold up delivery.

The study considers three aspects of design performance: alignment with client intent, technical development to the required level, and support for actual activities. Management performance depends on whether the team can identify problems while they are cheaper to address, trace design decisions, and communicate the effects of a change to the relevant disciplines. A curtain-wall detail, for example, can shape the façade, alter interior sightlines, change a slab-edge connection, and affect procurement lead time. Its evaluation must follow those consequences across design, engineering, and project management.

The study asks three questions:

1. Which AI-assisted outputs are supported by the case evidence, and which still require independent review or a site check?
2. How can aesthetic choices, conditions of use, and physical performance be reviewed together and recorded separately?
3. How can project managers integrate AI-generated proposals into revision control, responsibility assignment, cost management, and scheduling?

## 2 Related work

Li et al. review generative AI applications by design stage, including concept imagery, three-dimensional form, plan generation, and performance evaluation. Pan and Zhang discuss the use of AI in construction engineering and management through knowledge representation, information fusion, natural language processing, and optimization. These studies provide a basis for distinguishing image generation, structured data processing, and rule-based checking. [References 1–2](#references)

Research on BIM places the model within a broader framework of technology, processes, and collaboration. Whyte et al. examine how configuration management preserves information integrity during change on complex projects. The UK BIM Framework guidance on the common data environment further explains information-container states and revision control. These studies support treating the controlled status of drawings, models, and specifications as a project management concern. [References 3–5](#references)

The RIBA Plan of Work informs the lifecycle stages. Post-occupancy research informs checks on how people experience buildings in use. NIST’s generative AI risk management guidance informs the discussion of generated errors, information integrity, and human oversight. The case findings themselves come from the anonymized project records. [References 6–9](#references)

## 3 Study design and materials

### 3.1 Case selection

The study uses an exploratory, retrospective two-case design. Both projects began with architectural floor plans already developed by their design teams and had reviewable records of iterations on different design problems. The comparison examines the conditions under which teams could verify AI-assisted outputs and the questions that required human review, mock-ups, or site testing. Differences in scope limit direct comparison of labor, accuracy, or deliverable maturity. [Case source C1, Sections 1, 2, and 10](#case-sources)

| Dimension | UAE Project 1 | UAE Project 2 |
| --- | --- | --- |
| Project focus | Building design involving several disciplines | Building design focused on façades, the backyard, and a light court |
| Main issues | Headroom, vehicle circulation, structural and MEP interfaces, and consistency across technical documents | Façade composition, views, shading, street-facing privacy, and privacy between dwellings |
| Core materials | Working records, model measurements, preliminary calculation summaries, drawing reviews, and pilot deliverables | Option comparisons, working records, and reviews of untextured models and presentation images |
| Documented stages | Comparison of options on an existing plan, engineering coordination, pilot drawing production, and preparation of material for consultant review | Design on an existing plan, including façade development and refinement of selected spaces |

The cases begin with existing floor plans. The records provide no case verification of formal issue, site construction, or performance in use.

### 3.2 Unit of analysis and inclusion criteria

An event concerns one identifiable design element and a change or correction, such as a ramp headroom review, a site model revision, or an option comparison for louver density. Repeated iterations of the same element remain part of that event. Events were selected from the main report, focused technical studies, and working records when they identified the element, the action, and the outcome. The account retains discovered issues, unresolved items, and checks still pending. Figure and table citations identify the corresponding report sections or records. [Case sources C1–C6](#case-sources)

Each event records five fields: the original requirements and inputs, the tools involved and their role, the resulting deliverable, the review outcome, and the evidence still needed. Findings distinguish four kinds of statement: **documented design decisions**, **documented model or document checks**, **process accounts in the source records**, and **verification methods proposed in this paper**. A single event may include several kinds of statement. Renderings can support aesthetic discussion and help identify representation errors. Confidence in what they depict about geometry, lighting, thermal performance, or use depends on the underlying model and any available measurements.

This revision retains the evidence from the original cases. Follow-up records from Project 1 through December 18, 2026, supply three events with an identifiable baseline, a deliverable, and a record of discrepancies reviewed. The internal issue instructions and scope and fee estimates document the conditions under which management decisions were being considered. Project 2 retains its role as a comparison through the original site and spatial experience studies. [Case sources C7–C10](#case-sources)

### 3.3 Analysis and review criteria

The analysis reconstructs each event from its baseline, change, review, and disposition. It then compares the two cases by how explicitly rules could be defined, the work performed, and the types of failure observed. The main report documents independent cross-checks of selected original drawings and calculations. This paper reports those findings with the relevant units and test scope. The literature review is targeted and provides theoretical and practical context.

The AI-assisted workflows described here can involve language or image generation, parametric modeling, scripts, and specialist calculations. When the record identifies a rule-based computation, the paper attributes it to the calculation tool. It attributes design choices to the people who made them. Where the record cannot separate tool and human contributions, it describes the combined workflow. [Case source C1, Sections 1, 5.2, 7, and 10](#case-sources)

## 4 Case findings

### 4.1 Engineering checks and visual representation

**Table 1. Selected events, observed changes, and limits of the evidence**

| Event | Case observation | Scope and outstanding checks | Anonymized source |
| --- | --- | --- | --- |
| Project 1 — Structural and MEP coordination | The team compared beam-and-column and thick-slab schemes and iteratively adjusted routes and provisions for services in the selected branch. The shaft study located gaps in vertical continuity at basement level and identified services affected by a proposed shaft move. | Clash results depend on model scope, detection rules, and permitted crossings. Services consolidation requires further checks on routing, spare shaft capacity, maintenance access, fire separation, and vehicle clearance. | C1 §§3.3, 8.1. C6 pp. 1–3, [Figure 1](#figure-1) |
| Project 1 — Ramp headroom | On the same ramp geometry, changing from the baseline slab to a locally thinner 150 mm slab improved minimum headroom from 2.17 m to 2.32 m. The area below the headroom target fell from 11.6 m² to 3.6 m². | An 80 mm shortfall remained at the critical boundary. The main report separately records a point at 2.41 m. Each result needs review against its own model revision, calculation limits, and finished levels. | C2 §§4–7, [Figure 2](#figure-2). C1 §§3.2, 5.2 |
| Project 1 — Corner columns and basement drive aisle | The original column position would intrude into a level basement drive aisle. The team compared a full-height relocation with keeping the upper column in place and transferring the load at basement level. The transfer option could accommodate both the upper corner stiffness requirement and the aisle layout. | Deflections are preliminary incremental estimates. Column and aisle coordinates, transfer and foundation design, connection deformation, and actual headroom remain subject to review. | C3 §§2–6, [Figure 3](#figure-3) |
| Project 1 — Concealed curtain-wall support | The model replaced exposed supports with concealed supports. For a heavy cladding scenario, the preliminary maximum member utilization ratio was about 0.48. A later check identified a conflict between the embedded component and the post-tensioning tendons. | The preliminary result depends on assumed loads and the analysis model. The connection still requires checks on anchorage, working space, installation sequence, and tolerances. | C1 §§3.4, 5.2 |
| Project 1 — Drawing notes and equipment tags | Independent review found that the second-floor air-conditioning terminal-unit note listed two more units than the equipment tags accounted for. The report records corrections to the source script and some drawing outputs, alongside a risk that issued copies could fall out of sync. | Closing the discrepancy requires checking the source data, exported drawings, and copies already distributed. | C1 §§5.2, 8.2 |
| Project 2 — Façade options and the model baseline | The team compared deep fins with planar glazing and shallow fins with angled glazing. An obsolete base drawing caused mezzanine glazing to revert to a solid wall in the model. Photorealistic representations also altered some openings. | Check opening geometry, depth, orientation, adjoining interfaces, and the area beside windows in the untextured model. Use presentation images to discuss materials and character, and assess shading and privacy by scenario. | C1 §§3.1, 5.1, 6 |
| Project 2 — Backyard and neighboring buildings | Adding neighboring buildings and boundary walls showed that the original backyard viewpoint was obstructed. Sections made it possible to check direct views from neighboring windows. A later design retained the tall volume and introduced a translucent outer layer for privacy. | Key distances were measured in the model. Site conditions still require confirmation. Design-stage comparisons can assess sightlines and trade-offs between daylight and usable space. | C4, [Figure 4](#figure-4) |
| Project 1 — Louver bands and the façade corner | Reducing louver density only at eye level matched both modeled view metrics of the fully thinned option, while retaining more summer shading and privacy from the measured street viewpoints. | Local thinning still increased visibility into the building from an opposite building at the same height. The results depend on eye height, observer location, and clear-sky assumptions. | C5 pp. 2–7, [Figure 5](#figure-5) |

#### Service riser classification and cross-floor change review

UAE Project 1 used the same revision of the architectural and mechanical, electrical, and plumbing (MEP) models to check each service against its purpose, floors served, and actual shaft compartment. A longitudinal section showed where routes shifted within ceiling voids and where they reached the basement. Several electrical, fire-protection water, condensate, and exhaust risers had defined compartments above grade but were dispersed in the parking garage below, with no corresponding continuous shaft. Moving the food-service lift shaft north would also reduce available space in the southern compartment of the northern ground-floor shaft and beside the main upper-floor shaft. The affected services would need to be rerouted first. The riser schedule flagged a separate labeling error: the model called kitchen make-up air an exhaust service, although grease-laden kitchen exhaust used its own shaft. [Case source C6, pp. 1–5](#case-sources)

<a name="figure-1"></a>

![Anonymized longitudinal shaft section. Blue and green lines show representative existing riser segments. The dashed enclosure marks a proposed basement shaft, and the arrow shows the proposed lift shaft movement. The right panel lists routes and checks.](figures/figure-01-shaft-coordination-section.png)

**Figure 1. Cross-floor relationship between the main service shaft and the food-service lift.** The anonymized section simplifies routes by floor. The dashed enclosure and arrow show the proposed basement consolidation and lift shaft movement. Both were preliminary review items. [Case source C6, pp. 1–3](#case-sources)

Cross-floor checking identifies which services a change will affect, where they shift, and who must review them before work starts. The report was prepared for design review. Before taking the proposed basement consolidation or lift relocation into the next stage, the architectural and MEP teams need to check available shaft space, maintenance access, fire separation, and the basement drive aisle’s clear width and headroom. [Case source C6, pp. 1–3](#case-sources)

These events illustrate three kinds of check. The first asks whether the model satisfies an explicit criterion, such as a clearance margin or clash rule. The second asks whether the test covers the required conditions, including the full path, finished dimensions, and construction tolerances. The third asks whether the issued document still reflects the decision that was reviewed. Changes to the inputs, test scope, or issued revision can require a fresh check even when the original calculation is repeatable.

### 4.2 Geometric constraints on ramp headroom

The study first corrected the modeled slab soffit level and the area the slab covered. It then expressed headroom using four traceable values: the upper finished floor level, the floor finish buildup, the structural slab thickness, and the ramp surface level. At the critical boundary, with the finished level held at +1.10 m, the finish buildup at 0.10 m, and the ramp surface at −1.47 m, headroom was 2.47 m minus the slab thickness. In this scenario, reaching 2.40 m by changing the slab alone would require a slab no thicker than 70 mm, below the thicknesses considered viable for the study’s options. The calculation quantified how much the structural options could recover and isolated the residual shortfall for other disciplines to address. [Case source C2, pp. 2, 4–6](#case-sources)

<a name="figure-2"></a>

![Ramp headroom study. The left panel relates the upper finished floor, slab soffit, and ramp surface. The right panel compares minimum headroom and the area below target for four structural options.](figures/figure-02-ramp-clearance.png)

**Figure 2. Section at the critical ramp boundary and comparison of structural options.** The comparison uses a 300 mm prestressed slab on the same ramp geometry as the baseline. The result for the steel-rib option includes fire protection. The section is an anonymized schematic. [Case source C2, pp. 2, 7, 8](#case-sources)

The study recommended supporting the slab at the ramp edge and locally shortening the span. A 150 mm conventional reinforced-concrete slab reduced the area below target from 11.6 m² to 3.6 m² without a new support in the drive aisle. The minimum headroom was 2.32 m, still 80 mm below the design target for that revision. Thinning some finishes, adjusting levels or the boundary, and redistributing the gradient remained options for a subsequent study. The main report’s 2.41 m figure comes from a separate model check whose revision and scope have not been matched to [Figure 2](#figure-2). Before issue, the full vehicle path, finished surfaces, attached components, and construction tolerances need to be checked against one coordinated geometry. [Case source C2, pp. 6–9. C1, Sections 3.2 and 5.2](#case-sources)

### 4.3 Corner column transfer above the basement drive aisle

The upper corner slab supports stone cladding. The study assessed incremental deflection after cladding installation against a 10 mm project target. Across three observation points, the single-column option with local thickening gave a maximum of 18 mm. Keeping both columns and extending the locally thickened area reduced the maximum to 9 mm. Moving one column for its full height into the island beside the basement drive aisle increased the maximum in the upper structure to 16 mm. The column conflict occurs in the **level drive aisle** beyond the bottom of the ramp. Its headroom must be assessed against the local aisle level and transfer structure. [Case source C3, pp. 2–4, 7](#case-sources)

<a name="figure-3"></a>

![Corner-column study. The upper panel compares maximum incremental deflection for three column arrangements. The lower panels illustrate local and drive-aisle-spanning transfer options.](figures/figure-03-corner-column-transfer.png)

**Figure 3. Upper-level deflection and two basement load-transfer options.** Values in the upper panel are the maximum incremental deflections across the source report’s three observation points. The lower panels show anonymized load paths and estimated headroom over the same level aisle. [Case source C3, pp. 3–6](#case-sources)

With the upper column kept in place, the local transfer slab moved the basement column into the island, concentrating the effect at the aisle edge. The alternative transfer band was supported at both ends and spanned the full aisle. The source report estimated that the two options would add approximately 3–5 m³ and 12–13 m³ of concrete, respectively. The study favored the local option. Detailed design still needs to review the upper slab, transfer slab, basement column, and foundation together. The deflection check for the cladding must account for settlement and rotation of the transfer system, and vehicle headroom should be reviewed against a controlled section. [Case source C3, pp. 5–7](#case-sources)

### 4.4 Site modeling and the backyard design

Early backyard images for UAE Project 2 used relatively open rear and corner viewpoints. After the team added neighboring buildings, boundary walls, and passages from the site information, it found that a nearby building would obstruct the original camera position. In the model, the nearest building to the rear was about 3.9 m from the rear façade. The narrow yard inside the project boundary wall had about 1.3 m of clear width. The first dimension describes the gap between buildings, whereas the second describes usable space on the project site. The team moved to overhead views, sections, and places where a person could actually stand. It then reassessed the yard’s scale, visible sky, and sightlines from neighboring windows. [Case source C4, November 14 at 10:35, 15:44, and 16:35](#case-sources)

<a name="figure-4"></a>

| Figure 4a. Site context model | Figure 4b. Sectional view of the backyard |
| --- | --- |
| <img src="figures/figure-04a-backyard-context.jpg" width="508" alt="Overhead model showing the narrow yard between the rear façade and a neighboring building mass"> | <img src="figures/figure-04b-backyard-experience.jpg" width="200" alt="Sectional image showing an adult and child between the boundary wall and the interior glazing"> |

**Figure 4. Backyard context and spatial character.** (a) Neighboring building masses and an overhead view explain the relationship between the yard and rear façade. (b) An early design-intent image uses people and furnishings to convey scale. The controlled model and drawings govern revisions and dimensions. [Case source C4, two images supplied by the project team](#case-sources)

The site model also affected the design. Sections from neighboring upper-level windows showed direct views through the original full-height clear glazing into the ground-floor reception and upper office. The revised light-court option kept the tall volume and used translucent outer glazing to admit daylight while reducing direct views. The team then compared a deeper full-height light court with a narrower light slot achieved by removing only the balcony. That comparison brought the trade-off between daylight and usable upper-floor area back to design review. The records support findings about geometric sightlines and design changes. Quantitative simulation, full-scale mock-ups, and site review can further assess daylight, reflections, and nighttime privacy. [Case source C4, November 16 at 14:36 and 15:30, and November 17 at 12:23 and 12:42](#case-sources)

The site model provided a reference for reviewing renderings. The log records that the first image depicted the narrow passage beyond the boundary wall as open sky. A revision added a high wall absent from the model. The team overlaid linework on the images to check the boundary wall, ground plane, and relationship to neighboring buildings. Establishing the site conditions before comparing options helped reveal both infeasible viewpoints and overlooked constraints on use. [Case source C4, November 14 at 23:18 and 23:36, and November 15 at 00:09](#case-sources)

### 4.5 Louver bands and comparison across design objectives

UAE Project 1 divided one façade into three bands. The upper band addressed oblique sunlight. The middle band spanned seated and standing eye heights. The lower band primarily screened upward views from the street. The team compared three options using the same model and observation conditions: retain the original density, halve the density only in the middle band, or halve it across all three bands. The bands allowed the team to assess the benefit of opening the façade at eye level while keeping the areas most relevant to shading and privacy at their original density. [Case source C5, pp. 2–3](#case-sources)

<a name="figure-5"></a>

![Three louver density schemes and a comparison table. Thinning only the middle band and thinning all three bands produced the same two modeled view metrics but differed in summer shading and street-facing privacy.](figures/figure-05-facade-louver-tradeoffs.png)

**Figure 5. Louver density by band and modeled performance metrics.** View, shading, and inward visibility metrics apply to the main façade. The anonymized diagrams show louver counts. The façade corner was evaluated separately under different calculation conditions. [Case source C5, pp. 2–3, 6](#case-sources)

Both the middle-band-only and the fully thinned options reached 94% on the seated target-view metric and 73% on the skyline-view metric. Thinning only the middle band blocked 65% of direct summer sunlight, compared with 41% for full thinning and 74% for the baseline. The middle-band-only option maintained the modeled inward visibility from the measured street positions. From the opposite building at the same height, inward visibility rose from 30% to 55%. The source report therefore recommended thinning only the middle band and using glazing and adjustable shading to further address low-angle sunlight and same-level sightlines. All three options used the same upward-tilted horizontal blades at the corner. These continued the façade’s horizontal rails and separately addressed upward street-corner views and direct sunlight. The corner comparison used a different level reference from another design stage, so the main-façade comparison excludes it. [Case source C5, pp. 3–7](#case-sources)

The percentages were calculated for specific eye heights, observer positions, and clear-sky sun positions. The shading percentage describes geometric obstruction of direct sunlight. Actual illuminance, heat gain, and comfort also depend on glazing performance, weather, and shading operation. The report records that generative renderings made the middle band appear more transparent than the model. The client can use renderings to assess the horizontal rails and façade rhythm, verify louver counts and obstructions in the controlled model, and review a full-scale mock-up from interior, street-level, and same-level viewpoints. [Case source C5, pp. 4, 7](#case-sources)

### 4.6 Aesthetics and spatial use

Aesthetic review requires clear representations of space and materials. Comfort review requires defined activities, times, and environmental conditions. The following three scenarios turn documented project intentions into tasks that other building types can use. The mock-ups and measurements in the final column are proposed verification methods.

**Table 2. Translating design intent into verification scenarios**

| Scenario and source | Client intent and documented work | Model-based assessment and limits | Proposed mock-up or measurement |
| --- | --- | --- | --- |
| Entry to atrium (Project 1, C1 §§3.3, 6) | The route moves from a brighter reception through a lower, darker transition before opening into the atrium. One structural option intruded into the atrium, showing that the spatial principle needed to carry into discipline coordination. | Eye-level views along a common route can check when the atrium comes into view, the interfaces along the route, and clearances. Modeled lighting and water-feature sound represent specified conditions. | Review a full-scale sample of the lighting and finishes from corridor to atrium. Once the water feature operates, compare the acoustic environment with it on and off. After completion, ask first-time visitors to walk the route and record where they hesitate. |
| Study-like shared workplace (Project 1, C1 §6) | Long tables, focus booths, soft lighting, and sound-absorbing materials create distinct settings for collaboration and quiet work. The report flagged circulation at full occupancy, screen sightlines, and disruption from calls as matters for review. | Furniture and occupant envelopes support geometric clearance checks at full occupancy. Acoustics, ventilation, and glare require actual components and operating conditions. | Build a full-scale workstation with representative furniture, lighting, screens, and partitions. Test calls and full occupancy. After occupation, review occupancy, air speed, and complaint records. |
| Upper-floor views and shading (both cases, C1 §§3.1, 6) | Project 1 sought distant views from every seat at a round table and wanted light fittings kept out of those views. Project 2 showed that fins, glazing angle, and sill design affect seated sightlines and use of the window area. | Geometric obstructions can be assessed by orientation, seated eye height, and shading state. The case records do not establish an on-site pass for all seats. | Build a full-scale window mock-up. Compare reflections, color, privacy, and seated views at representative sun positions and at night. Recheck from the same positions after construction and record how often users need to close the shading. |

The scenario method can transfer to other building types. A hospital could follow first-time patients from drop-off to the consulting room. A residential project could assess arrival routines and nighttime privacy. An office could test peak circulation and video calls. Post-occupancy evaluation can combine observed behavior, user feedback, and environmental measurements to help distinguish design, construction, commissioning, and operational factors. [References 8–9](#references)

### 4.7 Model-to-CAD handover and drawing checks

UAE Project 1 needed drawings for consultants to review the architectural, structural, and MEP coordination. The team selected contemporaneous architectural and MEP models, recorded the structural scheme, file checksums, coordinate conventions, and level datums, and reprojected the affected drawings from the consolidated model. The architectural drawings used finished levels and equipment outlines. Structural and MEP drawings recorded structural levels, equipment envelopes, and routes according to their intended use. The handover had to establish where the geometry came from and which decisions each representation could support. [Case source C7](#case-sources)

The accompanying text schedule swapped the equipment assignments for two roof shafts. The team checked the architectural and MEP objects against the equipment record, corrected the assignments in the handover record, and checked the alignment of shaft boundaries across three architectural, structural, and MEP roof drawings. It reopened 40 DWG files, and the file audit reported zero errors for all 40. A separate check used the same viewport projections to compare lines and straight polyline segments in CAD and PDF on 38 technical sheets. Circles, fills, fonts, and dimension blocks require separate checks. [Case source C7](#case-sources)

<a name="figure-6"></a>

![Anonymized model-to-CAD handover. The top row shows controlled architectural and MEP inputs, common coordinates and levels, drawing production, and verification by reopening and comparing files. The bottom shows the reported and corrected roof equipment assignments.](figures/figure-06-model-to-cad.png)

**Figure 6. Model-to-CAD handover and reconciliation of roof equipment assignments.** Generic identifiers represent equipment and shafts. The diagram shows how assignments were checked. Reopening 40 DWG files and comparing straight segments on 38 technical sheets were distinct checks, each with its own scope. [Case source C7](#case-sources)

The case verifies that the files could be opened, specified geometry could be aligned, and accompanying notes could be traced to the inputs. Opening supports, drainage, maintenance access, acoustics, and post-tensioning remained listed for consultant review. The recipient's acknowledgment would establish which files and uses were accepted. Formal issue would require the relevant discipline approvals. See [Section 6.3](#63-consultant-handover-and-accountability) for the proposed responsibilities and handover record.

### 4.8 Second-floor landmark sightline and image review

UAE Project 1 sought a view of a distant landmark from a second-floor window while retaining the façade louvers and stone surround. A fin obstructed the original view. Using the same model, the team compared five viewpoints and selected a position 0.55 m along the window at an eye height of about 1.40 m. It recorded the lens settings and retained the architectural geometry, fin angles, and CAD baseline. Sampled rays and the direct model render showed the landmark's tip and upper portion from the selected view, while surrounding masses obscured its lower portion. The result depends on that viewpoint, assumed glazing treatment, discrete ray samples, and context geometry that includes estimated heights. [Case source C8](#case-sources)

The team compared the direct model render with an AI-refined image prepared for presentation. On the same image frame, the landmark tip in the refined image sat about 31 pixels below its model projection, and details of the surroundings also changed. The team replaced the presentation viewpoint and retained both renderings for comparison. The controlled geometry and ray records support review of visibility. The refined image supports discussion of materials and atmosphere. [Case source C8](#case-sources)

<a name="figure-7"></a>

![Anonymized sightline diagram. On the left, a louver blocks the original ray and a ray from a camera shifted along the window reaches the upper part of a generic landmark. On the right, generic markers show the difference between the projected tip and the tip shown in the refined image.](figures/figure-07-landmark-sightline.png)

**Figure 7. Second-floor viewpoint adjustment and displacement in the refined image.** The plan and landmark are schematic and drawn without a scale. The displacement describes the difference between tip locations in two images of the same size. [Case source C8](#case-sources)

A full-scale window mock-up should check the louvers, frame, and glass reflections at representative seated and standing eye heights, recording the shading position, time of day, and visible part of the target. A post-occupancy review should repeat the checks at the corresponding positions and record whether glare or warmth prompts users to adjust shading. The available model finding covers one selected second-floor position. Sightlines from every seat at the third-floor round table in Table 2, as well as actual shading and comfort, require their own checks.

### 4.9 Structural report comparison and independent checks

UAE Project 1 compared a preliminary structural report with a separate calculation package. Reviewers matched 80 column segments by level and member, checked load-combination labels and sections, and compared the reported axial forces with two simplified calculation approaches. Using a difference of up to 20% as a descriptive grouping, the coupled slab model placed 24 of 80 segments in that group. The tributary-area method placed 43 of 80 in it. Both comparisons used the same reference report. Loads and supports had yet to be fully harmonized. The counts show how the comparison changed with the calculation approach, using preliminary reported figures as the benchmark. [Case source C9](#case-sources)

The follow-up reviewed all 42 rows of the updated issue list. Reviewers recalculated selected punching-shear ratios from tabulated inputs and examined how nearby openings and beam strips affected the candidate control perimeter. Differences in the perimeter were flagged for discipline review. Repeating a calculation can establish the numeric relationship for the given inputs and formula. An independently constructed simplified model can test sensitivity to supports or load paths. Professional approval still requires confirmation of loads, supports, effective sections, original analysis models, and applicable checks. [Case source C9](#case-sources)

<a name="figure-8"></a>

![Anonymized structural cross-check. The column diagram shows an opening and a beam strip as inputs to checking the effective perimeter. The bars show that 24 and 43 of the same 80 column segments fell within 20 percent of the corresponding reported values under the two calculation approaches.](figures/figure-08-structural-cross-check.png)

**Figure 8. Column perimeter review and comparison of column-segment results.** The left panel illustrates check inputs without reproducing the design geometry. The right panel uses 80 matched segments as its denominator. The 20% threshold groups results for description. Technical acceptance criteria require professional confirmation. [Case source C9](#case-sources)

The work produced traceable discrepancy tables, recalculation inputs, and a list of assumptions to confirm. The comparison counts and the 42-row issue review cover different scopes. The consultant handover should retain the stated basis of each. With the original analysis files and confirmed design conditions, the consultant can determine which differences follow from loads, supports, or modeling assumptions and decide how to address them.

## 5 Discussion

### 5.1 Assessing fitness for use by task

At the same design stage, checking levels against a controlled model, generating a concept image, and deciding what spatial qualities to prioritize each demand different evidence. Tasks suited to automated checking typically have a defined input revision, rules that state what counts as correct, and a result that another process can reproduce. Aesthetics and functional use involve trade-offs that require agreement. Sightline checks can inform both views and privacy, but the client and design team must decide which condition takes priority and how much of the view they are prepared to give up for a particular activity.

Designing a floor plan from scratch means balancing room adjacencies, circulation, daylight, structure, approval requirements, and budget. Research demonstrates several generative approaches to exploring these problems. The two cases here provide observations only for work that followed an existing plan. For early planning, the project lead should first verify site information and the brief, then attach explicit checking criteria and a human review record to each option. [References 1, 6](#references)

The backyard case shows how the actual relationships between neighboring buildings, windows, and boundary walls can redefine the design problem. The louver study shows why observation conditions matter: a façade change can have different effects on privacy at street level and in an opposite building at the same height. Before comparing options, establish a site baseline and specify the observer, viewpoint, time, and conditions. [Case sources C4–C5](#case-sources)

### 5.2 Matching errors to review methods

| Error type | Early indicator | Verification |
| --- | --- | --- |
| Base drawing or revision error | A corrected opening disappears again, or disciplines cite files with different dates or statuses. | Check the effective document register, trace references and superseded versions, and spot-check the files recipients received. |
| Misread intent or element | Architectural drawings preserve an atrium, but the engineering model introduces a member across it. A rendering alters an opening. | Have the design lead organize a same-view comparison of drawings and model, then check protected elements against the client decision record. |
| Numerical or assumption error | An estimate appears as a confirmed value, or a drawing note conflicts with the equipment schedule. | Recalculate the inputs and units, reconcile drawings and model schedules, and assign an approver to underlying assumptions. |
| Discipline or construction interface error | A component calculation passes but insufficient space remains for assembly, or a spot headroom check misses part of the vehicle path. | Use a common section or model to review discipline interfaces. Specify construction tolerances and site checks. |
| Execution or handover error | A batch run leaves elements missing, or a report says a change was made while the recipient still has the old file. | Keep a recoverable revision, check element counts and critical locations before and after the change, and confirm receipt after issue. |

The review methods draw on the selected events and the error categories in the main report. Reviewers should assess the legibility of AI outputs, the repeatability of calculations, and the integrity of controlled files separately. For consequential decisions, a second pass by the same tool can supplement a review. An independent check should use confirmed source information, rules, views, or calculations. [Case source C1, Section 5](#case-sources) · [References 5, 7](#references)

The two projects' visual records support the same sequence of checks. In Project 2, neighboring obstructions were missing from the model, and adding the site context led to viewpoints a person could actually occupy. In Project 1, the refined image shifted the landmark even though the underlying geometry was controlled. Checking the site and feasible viewpoints first, then aligning presentation images with model views from the same camera, helps locate discrepancies in the inputs, viewpoint selection, or image processing. [Section 4.4](#44-site-modeling-and-the-backyard-design) · [Section 4.8](#48-second-floor-landmark-sightline-and-image-review)

### 5.3 Transferability and evidence limits

The transferable methods concern identifying inputs, organizing reviews, recording accountability, and tracking change. Each project must establish its own headroom targets, construction tolerances, and conditions for professional approval. Both cases come from practice in the same period, with different project types and different depths of involvement. The evidence relies mainly on retrospective records, which may favor more consequential issues. It lacks a complete record of missed issues, human effort by task, and user feedback. With multiple software tools and people involved in each workflow, the results cannot be attributed to a single tool.

The follow-up records support file reopening checks, modeled sightline checks, and conditional recalculations for consultant review. All three come from Project 1. Project 2 continues to provide a design comparison. The findings support analytical generalization. Other projects can test whether the methods work under comparable constraints. Industry-wide accuracy, time savings, and improvements in use require comparable studies designed to measure those outcomes. [Case sources C1, Section 10, and C7–C9](#case-sources)

## 6 Lifecycle management framework

### 6.1 Stages, deliverables, and responsibilities

The framework can be applied to residential, office, and public buildings. Clients and project managers should adapt it to the procurement route, applicable requirements, and contract. Early site capacity studies, procurement, construction, and operations are proposed applications of the framework. [References 4–6, 8](#references)

| Stage | AI-assisted tasks | Evidence and responsibility before proceeding |
| --- | --- | --- |
| Project inception and brief | Summarize interviews, leads on applicable requirements, and site records. Identify gaps and compare capacity scenarios. | The client confirms functional, investment, and operational objectives. The design lead confirms constraints and preconditions. |
| Site planning and concept | Use a common site model to compare areas, circulation, daylight, and spatial options on the same basis. | The client confirms the direction and the principles to retain. The design lead confirms the governing plan, critical neighboring conditions, and model sources, and records unresolved items. |
| Design development and coordination | Check clearances, openings, maintenance access, and discipline clashes. Log outstanding work. | Each discipline checks the model, assumptions, margins, and interfaces still open. The project manager sequences decisions. |
| Technical design and submissions | Help draft drawing sets, schedules, calculation summaries, and submission indexes. | Designated discipline leads review complete calculations, details, model-to-drawing consistency, and permitted file use. They provide sign-off as applicable. |
| Procurement and construction | Compare schedules, substitutions, and construction queries. Track construction-phase changes. | Cost, planning, and technical teams check price differences, lead times, and the critical path. The construction team verifies work using controlled drawings, mock-ups, and measurements. |
| Commissioning, handover, and operations | Summarize commissioning records, maintenance instructions, energy use, complaints, and outstanding defects. | Commissioning, construction, and facilities teams verify functional tests, handover information, and training. The operator arranges post-occupancy follow-up. |

### 6.2 From change request to closure

A change begins with a controlled revision and an identified element. The team records the need behind the request, then compares alternatives against the same baseline. For substantial changes, it should include estimate ranges and their basis, and identify effects on cost, the critical path, procurement, construction, and maintenance. After approval, the team updates the relevant drawings, models, schedules, and notes, confirms which revision recipients received, and closes the change using evidence appropriate to the stage.

For a change to a shading assembly, the architectural team checks appearance, views, and how people use the window area. Structural engineers check the supports, provisions, and loads. The MEP team checks nearby equipment and load assumptions. Cost and planning staff check supply, mock-ups, and replacement costs. Client agreement on the visual direction allows the professional reviews and mock-ups to proceed at their respective stages. The person responsible for issue records the decision, outstanding items, and which documents the new issue supersedes. [References 4–6](#references)

The ramp and corner-column studies illustrate what a handover should capture. The remaining 80 mm ramp headroom shortfall involves architectural finishes, vehicle-path geometry, and professional review ([Figure 2](#figure-2)). For the corner columns, the upper column positions must be passed to the architectural, structural, and parking designers as controlled inputs, together with the transfer scope, estimated quantities, and stiffness checks still needed ([Figure 3](#figure-3)). Both records should identify the model revision, differences between options, and the people responsible for verification. [Case sources C2–C3](#case-sources)

The proposed food-service lift relocation in the [shaft case in Section 4.1](#service-riser-classification-and-cross-floor-change-review) and [Figure 1](#figure-1) provides a change-record example. At the proposal stage, mark the affected compartments, changeover floors, and services in a section and schedule from the same revision. Architectural and MEP teams check space and routing and agree who will verify fire separation, maintenance access, and vehicle clearance. Once approved, update the controlled model, floor drawings, and riser schedule. Close the change with checks made against that same revision. [Case source C6](#case-sources)

### 6.3 Consultant handover and accountability

Internal issue instructions for Project 1 recorded differences in the intended building use, design requirements, and revision status across three historical drawing sets. The proposed process called for the authorized client representative to confirm the brief and approved decisions. The design lead would establish the coordination baseline, state which historical drawings could be used and for what purpose, and ask each consultant to identify the documents adopted and the items still open. [Section 4.7](#47-model-to-cad-handover-and-drawing-checks) documents checks before handover. Table 3 is a proposed record for the steps that require acknowledgment by the recipient. Receipt, review, professional sign-off, and formal issue each require corresponding evidence. [Case sources C7, C10](#case-sources)

**Table 3. Consultant handover register and acknowledgment**

| Step | Record and supporting evidence | Responsibility |
| --- | --- | --- |
| Confirm the appointment and intended use | Intended building use, agreed requirements, appointment scope, permitted materials, and authorized contacts | The client representative confirms requirements and the appointment. The design lead confirms the information to be adopted as design input. |
| Establish the issue baseline | Revisions and purposes of the model, drawings, calculations, and schedules, plus supersession, coordinates, file checks, and outstanding assumptions. List historical files separately. | The issuer registers and transmits the files. Each discipline checks its scope of use and interfaces. |
| Confirm receipt and intended use | Revisions actually opened, portions accepted for use, rework needed, open issues, and response dates | The receiving consultant confirms what it will adopt and review. The design lead tracks interfaces. |
| Sign off and close issues | Approval by the designated professional, evidence of issue closure, and the superseded files. Record whether use for submission or construction has been authorized. | Discipline leads carry out technical review. The authorized issuer controls what revision may be distributed and for which purpose. |
| Verify fees and effort | Like-for-like quotes for the full scope and for the scope using existing deliverables, the work actually reused or repeated, and final fees and labor records | Cost and project management staff verify scope, quotes, and final fees. The authorized client representative makes commercial decisions. |

AI can help prepare indexes, compare revisions, draft issue lists, and consolidate replies. The client representative confirms the appointment and decisions. The design lead coordinates the baseline and review. Consultants are responsible for the work they adopt and sign off on. The recorded fee scenarios use internal negotiating assumptions. Establishing a realized saving requires comparable formal quotes, a record of what the recipient actually accepted, and final fee records. [Case source C10](#case-sources)

### 6.4 Testable project management metrics

Teams planning to use AI can start by prospectively comparing recurring tasks, such as equipment schedule reconciliation, typical space layouts, and similar multidisciplinary changes. Before comparison, define the inputs, task complexity, timing boundaries, review criteria, and output maturity. The following metrics are proposed for future evaluation of the approach.

| Metric | Suggested measurement | Interpretation |
| --- | --- | --- |
| Delivery cycle and total human effort | Record elapsed time from complete inputs to a usable revision, as well as human hours spent generating, reviewing, correcting, and coordinating it. | Account for waiting and rework, and distinguish first-draft speed from total effort. |
| First-pass review acceptance | Deliverables accepted without substantive return divided by first-round submissions. | Use a consistent definition of substantive return and a consistent review depth. |
| Direct reuse by recipients | Deliverables that recipients confirm they adopted directly divided by deliverables they have reviewed. Define the unit counted and record items requiring adaptation separately. | Track the scope of adoption. Verify any savings in time and fees against their respective records. |
| Issue closure and reopening | Record issues closed before irreversible downstream work and issues subsequently reopened. | Test whether earlier detection leads to durable resolution. |
| Change-estimate error | Compare predicted cost and schedule effects with confirmed results for the same scope, and track them separately. | Distinguish design changes, supply conditions, and external factors. |
| Experience and operational performance | Record satisfaction, measurement conditions, complaints, and corrective actions by activity and time. | Assess performance against agreed objectives and note occupancy scenarios and building-system operating states. |

In a future study, separate teams could assess de-identified deliverables against a common standard. Reviewers could remain unaware of the production method where feasible. The evaluation should also record project type, input maturity, team experience, and software changes to explain differences across tasks.

## 7 Conclusions

The clearest engineering value in the two cases appeared in tasks with a controlled baseline, explicit rules, and a review record. AI-assisted design and engineering tools helped surface geometric conflicts, counting discrepancies, and version regressions earlier. Local model checks still require separate evidence about the full path, the interfaces, and performance in operation. Visual quality can make design discussion more efficient. Client preferences and occupant experience call for different checks through scenario-based reviews, mock-ups, and actual use.

When using AI across the project lifecycle, teams should connect task inputs, permitted uses, review responsibility, revision impacts, and issued results in one traceable record. Change reviews should also consider cost, schedule, and operating conditions. The practices can transfer across building types. Whether they reduce rework, shorten delivery, or improve experience should be tested on future projects with clearly defined baselines.

The follow-up extends the evidence to verifiable deliverables prepared for consultant review. Teams checked the model and drawings against a common baseline, verified a rendered view against modeled sightlines, and traced structural differences through independent calculations with stated assumptions. A consultant handover should capture the scope of the checks, unresolved assumptions, and what the recipient acknowledges. Professional approval, experience in the completed building, and realized financial outcomes each require their own records.

## Appendix A Client acceptance checklist

Record the **project or area, review date, and design and mock-up revisions**. Identify representative occupants, activities, times, and test criteria. Record a finding, evidence reference, and responsible role separately for each cell. Where a check is still pending, record the planned date.

| Scenario | Client acceptance | Model or mock-up verification | Post-occupancy experience |
| --- | --- | --- | --- |
| Arrival and spatial sequence | Confirm entrance legibility, the sequence of spaces, and primary sightlines. Record the selected revision and design principles to preserve. | Check the eye-level route, openings, clearance, and the lighting mock-up, plus the water feature or background sound where relevant. Record the level and conditions of verification. | Observe a first-time visitor’s route and peak circulation. Record hesitation, congestion, dwell time, and lighting or acoustic readings. |
| Work, social interaction, and dwell time | Confirm layout, relationships between activities, degree of enclosure, and privacy needs. | Simulate full occupancy and people passing each other. Mock up a work or gathering area and check glare, noise, and draft. | Follow up with representative users, comparing actual occupancy and system operation with circulation, comfort, and disruption. |
| Views, shading, and privacy | Confirm materials, view priorities, and acceptable shading and privacy trade-offs. | Check sightlines by seat, eye height, and shading position. Use a full-scale window mock-up to compare reflections, shading, and material appearance. Record sampling points and the level of verification. | Repeat measurements at the corresponding positions. Review shading use, perceived warmth, reflections, and visibility from outside in representative seasons, at critical sun angles, and at night. |

The landmark case currently supplies modeled samples at one second-floor position for the verification column. Record client acceptance, full-scale mock-up findings, and experience in use when the corresponding evidence is available. [Section 4.8](#48-second-floor-landmark-sightline-and-image-review)

**Follow-up record** — List open issues, owners, review dates, approved changes, and consequences for cost and schedule. Attach professional sign-off and physical test record references to the relevant issues.

## Appendix B Case and change record template

| Field | What to record |
| --- | --- |
| Element and baseline | Location, stage, effective file and revision, and higher-level design principles to retain |
| Trigger and inputs | Original requirement, source, input quality, applicable rules, unconfirmed assumptions, and who confirms them |
| Method and outputs | Human decisions, the scope of AI assistance, calculation tools, test conditions, and deliverable location |
| Alternatives and impacts | Effects on user experience, discipline interfaces, cost, critical schedule activities, procurement, and operations and maintenance |
| Decision and implementation | Decision-maker and date, approval conditions, updated files, recipients, and superseded revisions |
| Verification and open issues | Model or mock-up status, professional review, site checks, post-occupancy review, supporting evidence, and residual risks |

## Case sources

**C1.** Internal study of two building projects, fourth edition, December 2026, 11 pages. The paper retains original section locators and presents case material in anonymized terms with summarized numeric values.

**C2.** UAE Project 1. Basement parking ramp headroom study, second edition, December 2026, 9 pages. [Figure 2](#figure-2) draws on the section, option comparison, and notes on pp. 2, 7, and 8.

**C3.** UAE Project 1. Corner column positions and basement load-transfer study, first edition, December 2026, 7 pages. [Figure 3](#figure-3) draws on the deflection schedule, drive aisle relationships, and transfer options on pp. 3–6.

**C4.** UAE Project 2. Backyard and rear-façade working records, November 14–17, 2026, and two images the project team supplied: a site context model and a sectional view of the backyard. [Figure 4](#figure-4) places the two images side by side. Times in the text locate design activities in the working records.

**C5.** UAE Project 1. Façade louver density and corner strategy, December 2026, 7 pages. [Figure 5](#figure-5) is redrawn from pp. 2–3. Recommendations, corner assumptions, and representation limits are on pp. 4, 6, and 7.

**C6.** UAE Project 1. Preliminary review of service-shaft plans, longitudinal sections, and riser classification, November 2026, 8 pages. [Figure 1](#figure-1) is an anonymized redraw of the overview, section, and riser schedule on pp. 1–3.

**C7.** UAE Project 1. Model synchronization and CAD handover checks and a list of open technical items in the consultant review package, December 15–16, 2026. See the sections on model inputs, findings, and verification scope. [Figure 6](#figure-6) draws on the roof equipment reconciliation and drawing verification workflow.

**C8.** UAE Project 1. Second-floor viewpoint record, ray intersections, and paired direct and refined images using the same frame, December 16, 2026. See the entries for the viewpoint change and the revised drawing book. [Figure 7](#figure-7) draws on the recorded viewpoint shift, occlusion, and image displacement.

**C9.** UAE Project 1. Independent comparison of two preliminary structural reports and checks on the revised report, December 14, 2026. See the statistics for 80 column segments, the column perimeter geometry trials, and the 42-row issue review. [Figure 8](#figure-8) uses the reported comparison counts and schematic geometry.

**C10.** UAE Project 1. Internal drawing issue instructions and consultant scope and fee scenarios, December 14–18, 2026. These inform the acknowledgment, sign-off, and fee verification process in [Section 6.3](#63-consultant-handover-and-accountability).

## Data availability

The case tables and figures provide anonymized extracts, redrawn diagrams, and two backyard images supplied by the project team. The new figures use generic identifiers, summary statistics, and schematic geometry. The original models, base drawings, georeferencing, calculation inputs, and consultant correspondence are private project materials. Full reproduction of the checks requires the relevant controlled revisions and inputs.

## Recommended citation

> *Trust and verification in AI-assisted architectural design and project management: An exploratory study of two anonymized cases and a lifecycle management framework* (v1.1, working paper, English edition). (2026). GitHub. [v1.1 release](https://github.com/saphlous/ai-architectural-design-project-management/releases/tag/v1.1)

## References

1. Li, C., Zhang, T., Du, X., Zhang, Y., & Xie, H. (2025). Generative AI models for different steps in architectural design: A literature review. *Frontiers of Architectural Research*, 14(3), 759–783. [DOI](https://doi.org/10.1016/j.foar.2024.10.001)
2. Pan, Y., & Zhang, L. (2021). Roles of artificial intelligence in construction engineering and management: A critical review and future trends. *Automation in Construction*, 122, 103517. [DOI](https://doi.org/10.1016/j.autcon.2020.103517)
3. Succar, B. (2009). Building information modelling framework: A research and delivery foundation for industry stakeholders. *Automation in Construction*, 18(3), 357–375. [DOI](https://doi.org/10.1016/j.autcon.2008.10.003)
4. Whyte, J., Stasis, A., & Lindkvist, C. (2016). Managing change in the delivery of complex projects: Configuration management, asset information and ‘big data’. *International Journal of Project Management*, 34(2), 339–351. [DOI](https://doi.org/10.1016/j.ijproman.2015.02.006)
5. UK BIM Framework. (2020). *Guidance Part C: Facilitating the common data environment (workflow and technical solutions)*, Edition 1. [Full text](https://www.ukbimframework.org/wp-content/uploads/2021/02/Guidance-Part-C_Facilitating-the-common-data-environment-workflow-and-technical-solutions_Edition-1.pdf)
6. Royal Institute of British Architects. (2020). *RIBA Plan of Work 2020*. [Official resources](https://www.riba.org/work/insights-and-resources/riba-plan-of-work)
7. Autio, C., et al. (2024). *Artificial Intelligence Risk Management Framework: Generative Artificial Intelligence Profile*. NIST AI 600-1. [DOI](https://doi.org/10.6028/NIST.AI.600-1)
8. National Research Council. (2001). *Learning from Our Buildings: A State-of-the-Practice Summary of Post-Occupancy Evaluation*. The National Academies Press. [DOI](https://doi.org/10.17226/10288)
9. Whole Building Design Guide. *Post Occupancy Evaluations*. [Practice guide](https://legacy.wbdg.org/resources/post-occupancy-evaluations)
