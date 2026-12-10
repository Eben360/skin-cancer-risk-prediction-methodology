<h1>Methodology for Scalable, Data-Driven Skin Cancer Risk Prediction and Early Detection Systems</h1>
<p class="subtitle">A research and implementation methodology focused on rural communities and outdoor worker populations across the United States</p>

<p>To accomplish the objectives of my proposed endeavor, I will implement a structured, six-phase research and implementation methodology integrating epidemiological assessment, occupational ultraviolet (UV) exposure analysis, clinical and population-health data integration, predictive risk modeling, image-assisted lesion triage where clinically and technically appropriate, teledermatology-enabled referral pathways, and prospective validation. The methodology will be designed to develop and deploy scalable systems that help identify individuals who may be at elevated risk of skin cancer, support timely clinical assessment of suspicious skin lesions, and improve access to dermatologic evaluation for rural residents and workers with substantial occupational sun exposure.</p>

<p>The proposed system will distinguish between two related but different analytical functions. First, an individual-level risk prediction component will estimate the likelihood of developing specified skin cancers over a defined time horizon using relevant personal, clinical, phenotypic, and cumulative UV-exposure factors. Second, a lesion-level assessment component may use standardized clinical images and machine-learning techniques to prioritize lesions that warrant clinician review. These components will not be treated as interchangeable: a person-level risk estimate does not diagnose a lesion, and an image-based triage result does not establish that a person has cancer. Any clinical interpretation, diagnostic decision, biopsy decision, or treatment recommendation will remain under the responsibility of appropriately qualified healthcare professionals.</p>

<p>The methodology will initially focus on melanoma and keratinocyte cancers, including basal cell carcinoma and cutaneous squamous cell carcinoma, while allowing the scope to be refined according to data availability, clinical relevance, and validation feasibility. Risk models for different cancer outcomes will be developed and evaluated separately where their predictors, incidence patterns, and clinical consequences differ. The system will integrate validated epidemiological and clinical information with occupational exposure characteristics, including duration and intensity of outdoor work, work schedules, seasonality, protective practices, and relevant environmental UV indicators.</p>

<p>The research design responds to several documented evidence gaps. The U.S. Preventive Services Task Force (USPSTF) has stated that evidence is insufficient to determine the balance of benefits and harms of clinician visual screening for asymptomatic adolescents and adults and has called for additional research involving diverse skin tones, risk-assessment tools, and social determinants of health [1]. The National Cancer Institute's Melanoma Risk Assessment Tool is an important existing resource, but its current stated scope is limited to non-Hispanic White individuals aged 20 to 70 and it is not validated for all members of that population [2]. Research on dermatology AI has also identified performance limitations on darker skin tones and uncommon conditions, supporting the need for diverse datasets and subgroup validation [3]. Accordingly, this endeavor will emphasize inclusive data development, transparent validation, clinician oversight, and careful evaluation before broad deployment.</p>

<p>The methodology will combine retrospective and prospective research, quantitative epidemiological analysis, machine-learning development, clinical image assessment, implementation research, and continuous performance monitoring. Data access, clinical partnerships, recruitment, institutional review, and any regulatory pathway will be established in accordance with applicable requirements and will not be assumed to exist before formal approval. The methodology will be implemented through the following phases:</p>

<h2>Phase 1: Target-Population Characterization, Epidemiological Assessment, and Research Data Infrastructure (Year 1)</h2>

<p><strong class="label">Objective:</strong> To characterize skin cancer risk and access barriers among rural residents and outdoor worker populations, define the target outcomes and study cohorts, and establish a reliable, ethically governed data foundation for model development.</p>

<h3>Methodological Approach and Activities:</h3>

<p>I will begin by conducting a structured review of epidemiological literature, clinical risk-assessment approaches, occupational UV exposure research, rural dermatology access studies, and existing skin cancer prediction tools. This review will identify established risk factors, limitations in current models, relevant clinical workflows, and evidence gaps affecting people with different skin tones and geographic or occupational backgrounds.</p>

<p>I will define the initial target populations using transparent criteria. Rurality will be characterized through recognized geographic classifications and relevant measures of access to care. Outdoor worker groups may include agricultural and forestry workers, construction personnel, utility and infrastructure workers, transportation and delivery personnel, landscaping and grounds-maintenance workers, and other occupations involving repeated outdoor exposure. Recruitment and cohort definitions will be refined with participating clinical, occupational-health, and community stakeholders.</p>

<h4>Risk-factor and exposure characterization</h4>

<p>I will identify and operationalize predictors supported by the scientific literature and available clinical evidence. Candidate individual-level variables may include age, personal and family history of skin cancer, prior precancerous lesions, number and characteristics of nevi where documented, history of severe sunburn or indoor tanning, skin phenotype and skin-tone measures, relevant medical history, immunosuppression, and other clinically justified factors. Race and ethnicity will not be used as substitutes for skin tone or biological phenotype; where collected, they will be treated as distinct demographic variables for equity assessment and model auditing.</p>

<p>Occupational UV exposure will be characterized using variables such as occupation and task type, years and hours spent working outdoors, time-of-day and seasonal work patterns, latitude and environmental UV conditions, availability of shade, use of protective clothing and sunscreen, and other relevant workplace practices. Where feasible, self-reported exposure information may be supplemented by worksite assessments, occupational-health records, or appropriately sourced environmental UV data. Exposure measures will be documented with their limitations and uncertainty.</p>

<p>I will separately identify access-related variables, including travel distance or travel time to dermatology services, availability of primary-care services, insurance and referral barriers where lawfully available, broadband or device limitations, and delays between identifying a concerning lesion and receiving a clinical assessment. These variables will principally inform access planning and implementation analysis rather than being indiscriminately combined with biological risk predictors.</p>

<h4>Data sources, cohort construction, and outcome definition</h4>

<p>I will evaluate the suitability of data from clinical records, dermatology practices, pathology and biopsy reports, cancer registries, occupational-health programs, participant questionnaires, and prospective study activities. Publicly available population-level sources, including U.S. Cancer Statistics and National Cancer Institute Surveillance, Epidemiology, and End Results (SEER) resources, may support background epidemiological analysis and geographic prioritization [4]. Access to identifiable or restricted clinical datasets will require appropriate permissions, data-use agreements, and institutional review.</p>

<p>For person-level risk prediction, outcomes will be defined as incident, clinically confirmed skin cancer diagnoses within specified follow-up periods, using registry, pathology, or validated clinical records as appropriate. Melanoma and keratinocyte cancer outcomes will be distinguished where the data permit. For lesion-level model development, labels will be based primarily on histopathology when a biopsy has been performed, supplemented by documented specialist assessment and adequate follow-up for lesions not biopsied. The source and strength of each label will be recorded to reduce the risk of training on uncertain or inconsistent diagnoses.</p>

<p>I will establish data dictionaries, variable definitions, inclusion and exclusion criteria, coding standards, procedures for duplicate resolution, missing-data documentation, and quality-control checks. Where images are collected, the data structure will record relevant metadata such as anatomical site, image acquisition method, device type, lighting conditions, scale, and image-quality status. Patient-level identifiers will be separated from analytical datasets and protected through appropriate access controls and de-identification or pseudonymization procedures.</p>

<h4>Ethical governance and privacy safeguards</h4>

<p>Before accessing or collecting human-subject data, I will determine the applicable institutional review board (IRB) and human-subject research requirements. I will establish informed-consent procedures where required, data minimization practices, secure storage, role-based access, retention and deletion rules, and procedures for handling sensitive health and occupational information. Data handling will be designed to comply with applicable federal and state privacy requirements, including HIPAA where applicable.</p>

<h3>Performance Assessment:</h3>

<ul>
  <li>Completeness and traceability of the data dictionary, cohort definitions, and variable specifications.</li>
  <li>Proportion of records meeting predefined completeness and quality criteria for required predictors and outcomes.</li>
  <li>Availability of reliable outcome labels and documentation of the source and confidence level of each label.</li>
  <li>Representation of rural and outdoor worker subgroups, geographic areas, and a broad range of skin tones in the available data.</li>
  <li>Completion of required ethical, privacy, security, and data-governance reviews before data collection or use.</li>
</ul>

<p><strong class="label">Expected Deliverable:</strong> A Skin Cancer Risk and Access Evidence Repository, including target-population definitions, epidemiological and occupational exposure maps, data dictionaries, outcome-labeling standards, quality-control procedures, and an approved research data-governance framework.</p>

<h2>Phase 2: Predictive Risk Modeling and System Architecture Development (Year 2)</h2>

<p><strong class="label">Objective:</strong> To develop and compare clinically interpretable individual-level skin cancer risk models and, where supported by sufficient high-quality data, an image-assisted lesion triage component that can be integrated into a clinician-supervised early-detection workflow.</p>

<h3>Methodological Approach and Activities:</h3>

<p>Building on the population and data assessments completed in Phase 1, I will develop a modular modeling architecture that separates person-level risk estimation from lesion-level image assessment. This distinction will allow the system to answer two different questions: which individuals may warrant closer clinical risk assessment, and which submitted lesions may require timely professional review.</p>

<h4>Individual-level risk prediction</h4>

<p>I will begin with transparent statistical baselines, including multivariable regression and time-to-event methods where the longitudinal data support them. Depending on sample size, outcome frequency, predictor structure, and validation results, I will evaluate additional machine-learning approaches such as gradient-boosted decision trees or random forests. Model complexity will be justified by demonstrable improvement in predictive performance, calibration, and practical usefulness rather than by the use of advanced algorithms for their own sake.</p>

<p>Separate models or model heads will be considered for melanoma and keratinocyte cancers where the clinical endpoints and relevant predictors differ. The models will estimate risk over clearly defined time horizons and produce clinically interpretable risk strata or probability estimates. Candidate features will include personal and family history, relevant clinical and phenotypic variables, prior UV exposure, and occupational exposure characteristics. Access barriers will be assessed in the care-navigation component and will not be allowed to distort a clinical cancer-risk estimate without a clear scientific justification.</p>

<p>I will evaluate methods for handling missing data, correlated predictors, class imbalance, and potential overfitting. Feature selection and model tuning will be conducted only within training data, with validation data kept separate to reduce information leakage. Where appropriate, I will use regularization, resampling, weighting, or other documented techniques to address imbalanced outcomes. The final model specification will identify its intended population, exclusions, time horizon, limitations, and the clinical context in which the estimate may be considered.</p>

<h4>Image-assisted lesion triage, where justified by data and clinical need</h4>

<p>If the available image dataset contains sufficient quality, diversity, and reliable diagnostic labels, I will develop a separate image-assisted triage component using appropriately selected machine-learning or deep-learning methods. The component will be designed to identify image patterns associated with lesions that warrant review by a qualified clinician. It will not be represented as a standalone diagnostic authority. If suitable image volume, label quality, or demographic representation is not available, development of this component will be deferred while the person-level risk and referral-support components proceed.</p>

<p>Image development will use standardized clinical photographs and, where available and clinically appropriate, dermoscopic images. The acquisition protocol will specify focus, lighting, distance, orientation, anatomical site, scale, and minimum image-quality criteria. Images that fail quality checks will be rejected or routed for recapture rather than assigned an unreliable risk classification. Model development will account for differences between clinical and dermoscopic imagery and between devices or acquisition settings.</p>

<p>Labels for lesions will be linked to pathology results where available. The system will distinguish malignant, benign, and indeterminate or insufficiently characterized lesions as supported by the reference standard. The model will generate a triage or review-priority output with an explanation of relevant limitations; it will not tell a participant that they do or do not have cancer.</p>

<h4>System architecture and explainability</h4>

<p>I will design a modular architecture connecting participant intake, risk-factor capture, model inference, image-quality assessment, clinician review, referral navigation, and outcome tracking. The interface will communicate that outputs are estimates for decision support and are not substitutes for examination, biopsy, pathology, or professional judgment. Where feasible, I will incorporate interpretable predictor summaries, confidence or uncertainty indicators, and documentation of the main factors contributing to each risk estimate.</p>

<p>The architecture will be designed for secure operation in settings with limited connectivity. It will support appropriate mobile and web access, controlled data synchronization, audit logs, and role-based access for participants, trained community or occupational-health personnel, primary-care clinicians, and dermatology professionals. The system will be modular so that validated components can be updated without silently changing other functions.</p>

<h3>Performance Assessment:</h3>

<ul>
  <li>Discrimination of the person-level models using appropriate measures, such as area under the receiver operating characteristic curve (AUROC), area under the precision-recall curve (AUPRC), and concordance measures for time-to-event models where applicable.</li>
  <li>Calibration of predicted risks using calibration plots, calibration intercept and slope, Brier scores, and comparison of predicted and observed risks.</li>
  <li>Clinical usefulness assessed through decision-curve analysis or other appropriate net-benefit methods, subject to data suitability.</li>
  <li>For any image-triage model, sensitivity, specificity, AUROC/AUPRC, positive and negative predictive values, and false-negative patterns, reported with confidence intervals and in the context of the intended use.</li>
  <li>Model interpretability, computational performance, image-quality rejection rates, and consistency of outputs across repeat assessments.</li>
</ul>

<p><strong class="label">Expected Deliverable:</strong> A modular Skin Cancer Risk Prediction and Early-Detection System prototype comprising validated candidate person-level risk models, a documented optional image-triage component, model specifications, an explainable decision-support interface, and technical architecture documentation.</p>

<h2>Phase 3: Data Integration, Community-Based Access, and Clinician-Supervised Referral Pathways (Year 3)</h2>

<p><strong class="label">Objective:</strong> To integrate the predictive components with practical data-capture and referral workflows that can reach rural residents and outdoor workers, including individuals who face geographic, scheduling, connectivity, or other barriers to dermatologic care.</p>

<h3>Methodological Approach and Activities:</h3>

<p>During this phase, I will develop the data-processing and service-delivery infrastructure needed to move the system from a technical prototype toward controlled use in community and occupational settings. The implementation model will be designed around partnerships that may include rural primary-care practices, community health centers, occupational-health services, mobile health programs, local health departments, academic medical centers, and dermatology providers, subject to formal participation agreements and required approvals.</p>

<h4>Secure data integration and workflow automation</h4>

<p>I will develop secure data pipelines to receive, validate, standardize, and update relevant participant, clinical, occupational-exposure, and environmental information at appropriate intervals. Integration with electronic health records or other clinical systems will be pursued only where technically feasible and authorized through applicable agreements. Data-quality procedures will identify incomplete records, duplicate entries, inconsistent units, implausible values, and image-quality deficiencies before information is used by the models.</p>

<p>The system will support structured capture of occupational exposure history, personal risk factors, relevant clinical history, and participant-reported concerns. Environmental UV indicators may be incorporated as contextual exposure information, but will not be treated as a direct measure of an individual's cumulative dose unless supported by a validated exposure method. The system will preserve the provenance, date, and limitations of each data source.</p>

<h4>Accessible participation and clinical image capture</h4>

<p>To reach people in rural communities and outdoor occupations, I will evaluate practical points of access such as community health centers, rural primary-care practices, occupational-health clinics, employer-supported health programs, mobile health services, and other authorized community-based settings. The system will be designed for smartphone-compatible use and low-bandwidth environments, with offline data capture and secure synchronization where feasible.</p>

<p>Where lesion images are part of the workflow, trained personnel will follow a standardized capture protocol. Participants will receive clear information about the purpose of image capture, how images will be used, who may review them, and the limits of automated analysis. Image capture will require appropriate consent and privacy safeguards. The workflow will include image-quality checks and a recapture or in-person assessment pathway when images are inadequate.</p>

<h4>Teledermatology and referral navigation</h4>

<p>I will integrate store-and-forward or other suitable teledermatology workflows where participating clinicians and organizations are able to support them. Rural teledermatology research indicates that remote consultation can complement conventional care and improve access, although image quality and clinician participation remain important conditions for reliable use [5]. Accordingly, the proposed system will not treat remote image review as a replacement for in-person examination or biopsy when those are clinically indicated.</p>

<p>The system will route elevated-risk estimates, concerning participant-reported changes, or image-triage flags to an authorized healthcare professional for review according to locally approved protocols. It will support referral documentation, appointment navigation, follow-up reminders, and tracking of whether the participant reaches the recommended level of care. Urgent or concerning findings will be handled according to clinician-defined escalation procedures rather than an automated diagnosis.</p>

<h4>Targeted outreach and responsible screening practice</h4>

<p>Outreach will prioritize populations and settings identified through the Phase 1 assessment, including workers with substantial cumulative outdoor UV exposure and rural communities with limited access to dermatologic services. The implementation will support individualized risk assessment and clinician-directed evaluation. It will not assume that universal routine visual screening of all asymptomatic adults has been proven beneficial: the USPSTF currently states that evidence is insufficient to determine the balance of benefits and harms for that population [1]. Screening or evaluation decisions will therefore remain consistent with applicable clinical guidance, individual risk, symptoms, and clinician judgment.</p>

<h3>Performance Assessment:</h3>

<ul>
  <li>Successful and secure completion of the data flow from participant intake to clinician review and referral tracking.</li>
  <li>Participant accessibility measures, including successful enrollment, completion rates, image usability, and performance in low-connectivity settings.</li>
  <li>Time from data capture or an elevated-risk flag to clinician review and, where indicated, referral initiation.</li>
  <li>Referral completion and follow-up rates, including documented reasons for non-completion where available.</li>
  <li>Usability and workflow feedback from participants, trained personnel, primary-care teams, and dermatology reviewers.</li>
  <li>Privacy, security, consent, and audit-log compliance with the approved implementation protocol.</li>
</ul>

<p><strong class="label">Expected Deliverable:</strong> An integrated, access-oriented early-detection workflow connecting participant risk assessment, standardized data and image capture, clinician-supervised teledermatology or referral review, and follow-up navigation for rural and outdoor worker populations.</p>

<h2>Phase 4: Model Validation, Equity Assessment, and Clinical-Utility Evaluation (Year 4)</h2>

<p><strong class="label">Objective:</strong> To determine whether the developed models are accurate, calibrated, reliable, equitable, and clinically useful across different skin tones, occupational groups, rural settings, and image-acquisition environments before broader implementation.</p>

<h3>Methodological Approach and Activities:</h3>

<p>I will conduct a structured validation program using internal validation, temporal validation, and external validation across distinct clinical sites or geographic populations where suitable data and partnerships are available. Data will be partitioned at the patient level to prevent images or records from the same individual appearing in both training and test sets. Where feasible, temporal and geographic holdout sets will be used to assess performance under conditions that differ from the development cohort.</p>

<h4>Validation of person-level risk models</h4>

<p>For each cancer outcome and prediction horizon, I will compare predicted risk with observed outcomes. Discrimination will be evaluated using AUROC, AUPRC, and time-dependent or concordance metrics where appropriate. Calibration will be examined using calibration plots, calibration slope and intercept, Brier scores, and observed-to-expected event ratios. I will also assess the stability of risk classifications across clinically relevant thresholds and determine whether the estimates provide useful information beyond simpler baseline approaches.</p>

<p>Where sufficient follow-up and event counts exist, I will examine predictive performance across different time horizons and assess whether model performance changes over time. I will quantify uncertainty and report confidence intervals. Models that demonstrate inadequate calibration or materially unreliable performance will be recalibrated, revised, restricted to an appropriate population, or withheld from deployment.</p>

<h4>Validation of lesion-level image triage</h4>

<p>If an image-assisted component is developed, its validation will use an independent image set with reference labels established through pathology or appropriately documented specialist assessment. I will assess sensitivity and specificity at prespecified operating points, AUROC and AUPRC, predictive values at the prevalence of the intended setting, false-negative patterns, and image-quality failure rates. Performance will be evaluated separately for relevant lesion types and anatomical sites where sample sizes permit.</p>

<p>I will examine the effect of image device, lighting, focus, image resolution, compression, and clinical versus dermoscopic acquisition. The model will be tested on images from devices and sites not represented in model training when feasible. Any model that performs poorly on an intended image type or target population will be restricted or revised rather than generalized beyond the evidence.</p>

<h4>Equity and subgroup performance</h4>

<p>Because prior dermatology AI research has identified performance gaps involving darker skin tones and limitations in dataset demographic reporting, I will treat equity assessment as a required component of model validation rather than a secondary analysis [3]. Performance will be examined, where sample size and data quality permit, across skin-tone categories, race and ethnicity as separately measured demographic variables, age groups, sex, rurality, occupation, anatomical site, and relevant image-acquisition conditions.</p>

<p>I will compare subgroup-specific sensitivity, specificity, calibration, false-negative rates, and other appropriate measures. I will examine whether differences reflect data imbalance, label quality, exposure patterns, disease prevalence, image quality, or other factors. If a material subgroup performance gap is identified, I will investigate data enrichment, recalibration, threshold review, workflow changes, or restrictions on use. I will not treat a single fairness statistic as sufficient to establish equitable performance.</p>

<h4>Clinical utility and implementation risk</h4>

<p>I will assess whether use of the system improves the prioritization and completion of appropriate clinical assessments without causing unacceptable rates of unnecessary referrals, false reassurance, or missed concerning lesions. Decision-curve analysis and workflow-based utility measures will be considered where the data support them. Clinical utility will be evaluated in collaboration with qualified healthcare professionals, who will review the proposed thresholds, escalation procedures, and communication of uncertainty.</p>

<p>I will document model limitations, intended users, intended setting, contraindications or exclusions, known failure modes, and the consequences of false-negative and false-positive outputs. A risk-management review will identify safeguards such as clinician confirmation, urgent escalation criteria, minimum image-quality standards, and instructions not to delay care for a concerning lesion because of a low model score.</p>

<h3>Performance Assessment:</h3>

<ul>
  <li>External discrimination and calibration performance across validation cohorts and time periods.</li>
  <li>Subgroup performance and the magnitude of any differences across skin-tone, demographic, occupational, geographic, and image-acquisition groups.</li>
  <li>False-negative and false-positive rates, including documented review of clinically important errors.</li>
  <li>Model robustness under changes in camera, lighting, clinical site, participant mix, and data availability.</li>
  <li>Decision-analytic and workflow evidence concerning referral prioritization, avoidable referral burden, and potential clinical usefulness.</li>
  <li>Completion of documented clinical, technical, privacy, and regulatory risk assessments before progression to wider deployment.</li>
</ul>

<p><strong class="label">Expected Deliverable:</strong> A Skin Cancer Model Validation and Equity Report documenting external performance, calibration, subgroup results, clinical-utility findings, limitations, risk controls, and evidence-based decisions about whether each component is suitable for further prospective use.</p>

<h2>Phase 5: Prospective Pilot Deployment, Empirical Evaluation, and Stakeholder Decision Support (Year 5)</h2>

<p><strong class="label">Objective:</strong> To evaluate the feasibility, safety, accessibility, operational performance, and clinical usefulness of the validated system through controlled pilot applications involving rural and outdoor worker populations and qualified healthcare partners.</p>

<h3>Methodological Approach and Activities:</h3>

<p>Following completion of the relevant approvals and validation requirements, I will conduct prospective pilot applications in selected rural and occupational settings. Participating sites may include rural primary-care practices, community health centers, occupational-health providers, mobile health programs, and dermatology services. Site selection will consider population need, clinical capacity, data connectivity, referral availability, and the ability to provide appropriate follow-up.</p>

<p>The pilot design will specify the target population, inclusion and exclusion criteria, recruitment procedures, consent process, clinical oversight, data collection schedule, referral and escalation protocol, adverse-event or safety-event reporting, and analysis plan. Depending on feasibility and ethical approval, the evaluation may use a prospective cohort design, a pragmatic implementation study, or a controlled comparison of workflow approaches. The selected design will be stated before data analysis to reduce selective reporting.</p>

<h4>Prospective evaluation of risk assessment and early-detection workflow</h4>

<p>I will evaluate whether the system can reliably collect relevant risk information, identify participants for clinician-directed assessment, support standardized image capture where used, and connect participants to appropriate clinical review. The pilot will measure the proportion of participants completing each workflow stage and document barriers such as connectivity, scheduling, transportation, cost, language, or workplace constraints.</p>

<p>For participants referred for clinical assessment, I will track the time from initial assessment or system flag to clinician review, referral initiation, appointment completion, diagnostic workup, and pathology result where available and authorized. The study will distinguish system-generated prioritization from the clinician's final assessment and diagnosis. Any confirmed skin cancer outcome will be recorded using the appropriate clinical reference standard.</p>

<h4>Evaluation of operational and participant outcomes</h4>

<p>I will assess enrollment and participation rates, completeness of risk-factor data, image capture success, rate of images accepted as clinically usable, frequency of manual review, referral completion, time to specialist assessment, and participant understanding of system outputs. Where feasible, I will measure user satisfaction, clinician workload, workflow burden, and the resources required to operate the system in rural or occupational settings.</p>

<p>Clinical outcome measures may include the number and type of lesions referred for further assessment, diagnostic yield among completed referrals, benign-to-malignant referral patterns, and stage at diagnosis where sufficient sample size and follow-up permit. These measures will be interpreted cautiously. A pilot may establish feasibility and workflow performance, but will not by itself establish that the system reduces skin cancer mortality or improves long-term survival. Such conclusions would require appropriately powered and sufficiently long-term studies.</p>

<h4>Stakeholder review and refinement</h4>

<p>I will establish structured feedback mechanisms with participating workers, rural community representatives, primary-care clinicians, dermatologists, occupational-health professionals, and relevant institutional stakeholders. Feedback will be used to identify practical barriers, improve consent and communication materials, refine image-capture guidance, strengthen referral navigation, and adjust the interface or workflow where necessary.</p>

<p>I will prepare technical reports and implementation briefs describing the pilot design, population served, system performance, referral outcomes, equity findings, limitations, and recommended modifications. Where appropriate and consistent with privacy, institutional permissions, and publication standards, findings will be disseminated through professional presentations, peer-reviewed research, and stakeholder briefings.</p>

<h4>Regulatory and deployment readiness</h4>

<p>Before any clinical deployment beyond an appropriately approved research or pilot setting, I will assess the intended use and regulatory status of each software function. FDA guidance explains that software functions intended to analyze medical images or provide certain patient-specific diagnostic or triage outputs may fall within medical-device oversight, depending on the function and intended use [6,7]. I will therefore obtain appropriate regulatory and clinical guidance and pursue any required FDA authorization or other applicable approvals before marketing or deploying a regulated function. I will not assume that describing the system as decision support removes it from regulatory oversight.</p>

<h3>Performance Assessment:</h3>

<ul>
  <li>Feasibility of recruiting and retaining participants from the intended rural and outdoor worker populations.</li>
  <li>Completion rates for risk assessment, image capture where applicable, clinician review, referral, and follow-up.</li>
  <li>Time intervals from risk identification to clinical review and completion of indicated assessment.</li>
  <li>Clinical referral yield and documented diagnostic outcomes, interpreted in light of sample size and study design.</li>
  <li>Participant and clinician usability, acceptability, workflow burden, and access barriers.</li>
  <li>Safety events, inappropriate reassurance, missed escalations, and operational failures, together with corrective actions.</li>
  <li>Completion of regulatory and institutional requirements applicable to the intended deployment.</li>
</ul>

<p><strong class="label">Expected Deliverable:</strong> A Prospective Pilot and Clinical-Utility Evaluation Report, together with a refined deployment model, documented workflow protocols, stakeholder feedback, and a regulatory-readiness assessment for the system components intended for further implementation.</p>

<h2>Phase 6: Continuous Evaluation, Model Monitoring, and Methodological Improvement (Throughout Implementation and Beyond Year 5)</h2>

<p><strong class="label">Objective:</strong> To maintain the reliability, safety, equity, transparency, and practical usefulness of the predictive and early-detection systems as populations, exposure patterns, clinical practices, and data environments change.</p>

<h3>Methodological Approach and Activities:</h3>

<p>Continuous evaluation will be integrated into all stages of the endeavor rather than treated as a final activity. I will establish procedures for monitoring model performance, data quality, workflow outcomes, and subgroup reliability from initial development through prospective pilots and any subsequent authorized deployment.</p>

<p>I will monitor changes in population characteristics, occupational exposure patterns, referral practices, image acquisition devices, disease prevalence, and clinical data availability that may affect model performance. Relevant indicators will include data drift, changes in predictor distributions, deterioration in calibration, shifts in false-negative or false-positive rates, and differences in performance between development and operational settings.</p>

<p>Where performance changes are detected, I will investigate the underlying cause before modifying the model. Updates may include recalibration, revision of data-processing procedures, additional training data, changes to image-quality requirements, or restrictions on the intended population or setting. Any retraining or material model change will be documented, evaluated against independent validation data, and handled in accordance with the applicable regulatory requirements and any authorized change-control process. The system will not silently self-modify in a clinical setting.</p>

<p>I will maintain version-controlled records of datasets, feature definitions, model parameters, validation results, image-capture protocols, software releases, risk controls, and known limitations. Audit trails will support the reconstruction of which model version generated a particular output and what data were available at the time. Access to sensitive data will remain subject to approved governance and privacy protections.</p>

<p>I will periodically review feedback from clinicians, participants, community partners, occupational-health stakeholders, and other authorized users. This feedback will inform improvements to accessibility, risk communication, referral navigation, image-capture guidance, and the practical integration of the system into rural and workplace health settings.</p>

<p>To support transparency and responsible research dissemination, I will document methods, validation protocols, and aggregate findings through appropriate technical reports, peer-reviewed publications, and professional platforms. Any sharing of code, model documentation, or de-identified data will be subject to institutional permissions, licensing conditions, privacy safeguards, and applicable restrictions. The purpose will be to enable qualified researchers and healthcare stakeholders to evaluate the methodology and reproduce appropriate analyses without exposing protected health information.</p>

<h3>Performance Assessment:</h3>

<ul>
  <li>Periodic monitoring of discrimination, calibration, false-negative and false-positive patterns, and subgroup performance.</li>
  <li>Identification of data drift, changes in clinical workflow, or deterioration in image quality and model reliability.</li>
  <li>Documented review and validation of all material model updates and software changes.</li>
  <li>Completeness of model-version records, audit trails, technical documentation, and risk-management records.</li>
  <li>Evidence that stakeholder feedback leads to documented and evaluated system improvements.</li>
  <li>Continued compliance with relevant ethical, privacy, cybersecurity, clinical, and regulatory requirements.</li>
</ul>

<p><strong class="label">Expected Deliverable:</strong> A continuously maintained Skin Cancer Risk Prediction and Early-Detection System with documented model versions, monitoring procedures, updated validation evidence, clinical and operational safeguards, and a transparent record of methodological improvements.</p>

<h2>Overall Expected Impact and Methodological Outcomes</h2>

<p>Through the coordinated implementation of these six phases, I will establish an integrated, research-based skin cancer risk prediction and early-detection framework connecting epidemiological assessment, occupational UV exposure characterization, individualized risk estimation, image-assisted lesion triage where justified, clinician-supervised assessment, and referral navigation. The system will be designed to address both the technical challenge of producing reliable risk information and the practical challenge of connecting rural and outdoor worker populations to appropriate clinical services.</p>

<p>The resulting methodology and systems are intended to provide a structured mechanism for:</p>

<ol>
  <li>Improving identification of individuals who may be at elevated risk of skin cancer by combining relevant personal, clinical, phenotypic, and occupational UV-exposure information in validated risk models.</li>
  <li>Supporting earlier clinical assessment of concerning lesions through standardized image capture, optional image-assisted triage, and qualified healthcare professional review, without presenting automated outputs as definitive diagnoses.</li>
  <li>Expanding access to dermatologic evaluation for rural residents and outdoor workers through community-based participation, low-bandwidth-compatible tools, teledermatology workflows where available, and referral navigation.</li>
  <li>Improving the inclusiveness and generalizability of skin cancer prediction by evaluating model performance across diverse skin tones, demographic groups, occupations, geographic settings, and image-acquisition conditions.</li>
  <li>Generating empirical evidence on feasibility, model validity, referral completion, workflow performance, clinical utility, and implementation barriers to inform responsible future deployment and health-system decision-making.</li>
  <li>Strengthening research transparency and reproducibility through documented data standards, clinical outcome definitions, model validation, version control, monitoring, and responsible dissemination of methods and aggregate findings.</li>
</ol>

<p>The overall objective is to develop scalable systems that help identify risk, prioritize appropriate clinical attention, and reduce practical barriers between rural and outdoor worker populations and qualified skin cancer assessment. The endeavor will evaluate whether these systems improve access and care processes; any claim of reduced late-stage disease, morbidity, or mortality will require separate evidence from appropriately designed and sufficiently powered outcome studies.</p>

<h2>Research Grounding and Reference Materials</h2>

<p>The following authoritative and peer-reviewed materials inform the scientific rationale, data strategy, equity safeguards, occupational exposure variables, access model, and regulatory considerations described in this methodology. They are included as foundational references; the project will continue to review updated evidence as the work progresses.</p>

<div class="references">
<p>[1] U.S. Preventive Services Task Force. (2023, April 18). Skin Cancer: Screening. The USPSTF concludes that evidence is insufficient to determine the balance of benefits and harms of clinician visual screening for asymptomatic adolescents and adults and calls for additional research on diverse skin tones, risk-assessment tools, and social determinants of health. <a href="https://www.uspreventiveservicestaskforce.org/uspstf/recommendation/skin-cancer-screening" target="_blank" rel="noopener">https://www.uspreventiveservicestaskforce.org/uspstf/recommendation/skin-cancer-screening</a></p>

<p>[2] National Cancer Institute, Division of Cancer Epidemiology and Genetics. Melanoma Risk Assessment Tool (MRAT): Online Calculator and About the Calculator. Describes the tool's intended use and its current limits, including the population and validation scope. <a href="https://dceg.cancer.gov/tools/risk-assessment/melanoma-risk-assessment-tool" target="_blank" rel="noopener">https://dceg.cancer.gov/tools/risk-assessment/melanoma-risk-assessment-tool</a></p>

<p>[3] Daneshjou, R., et al. (2022). Disparities in dermatology AI performance on a diverse, curated clinical image set. Science Advances. Demonstrates limitations of dermatology AI models on diverse skin tones and the importance of diverse, pathologically confirmed evaluation data. <a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC9374341/" target="_blank" rel="noopener">https://pmc.ncbi.nlm.nih.gov/articles/PMC9374341/</a></p>

<p>[4] Centers for Disease Control and Prevention. U.S. Cancer Statistics Public Information Data and Data Visualization Tools. Provides cancer incidence and mortality data by geography and population characteristics; data availability differs by cancer site. <a href="https://wonder.cdc.gov/cancer.html" target="_blank" rel="noopener">https://wonder.cdc.gov/cancer.html</a></p>

<p>[5] Coustasse, A., Sarkar, R., Abodunde, B., Metzger, B. J., &amp; Slater, C. M. (2019). Use of Teledermatology to Improve Dermatological Access in Rural Areas. Telemedicine and e-Health, 25(11), 1022–1032. <a href="https://doi.org/10.1089/tmj.2018.0130" target="_blank" rel="noopener">https://doi.org/10.1089/tmj.2018.0130</a></p>

<p>[6] U.S. Food and Drug Administration. Artificial Intelligence-Enabled Medical Devices. Describes FDA oversight of AI-enabled medical devices and the importance of lifecycle management, development, validation, deployment, monitoring, maintenance, and modification. <a href="https://www.fda.gov/medical-devices/digital-health-center-excellence/artificial-intelligence-enabled-medical-devices" target="_blank" rel="noopener">https://www.fda.gov/medical-devices/digital-health-center-excellence/artificial-intelligence-enabled-medical-devices</a></p>

<p>[7] U.S. Food and Drug Administration. Clinical Decision Support Software Frequently Asked Questions and Policy for Device Software Functions and Mobile Medical Applications (September 2022). Explains that certain software functions, including functions that analyze medical images, may fall within medical-device oversight depending on intended use and functionality. <a href="https://www.fda.gov/medical-devices/software-medical-device-samd/clinical-decision-support-software-frequently-asked-questions-faqs" target="_blank" rel="noopener">https://www.fda.gov/medical-devices/software-medical-device-samd/clinical-decision-support-software-frequently-asked-questions-faqs</a></p>

<p>[8] National Institute for Occupational Safety and Health, Centers for Disease Control and Prevention. Sun Exposure at Work (September 30, 2026). Describes the relationship between outdoor occupational sunlight exposure and skin cancer risk, together with workplace and worker protection practices. <a href="https://www.cdc.gov/niosh/outdoor-workers/about/sun-exposure.html" target="_blank" rel="noopener">https://www.cdc.gov/niosh/outdoor-workers/about/sun-exposure.html</a></p>

<p>[9] Brumbaugh, B., Lally, J., &amp; Brodell, R. (2024). Rural access to dermatology services: a call to action. Dermatology Online Journal, 30(5). Discusses geographic and workforce barriers to dermatologic care in rural communities. <a href="https://doi.org/10.5070/D330564425" target="_blank" rel="noopener">https://doi.org/10.5070/D330564425</a></p>
</div>

<p class="qualification"><strong>Methodological qualification:</strong> This document describes a proposed research and implementation approach. It does not represent completed studies, secured clinical partnerships, established data access, regulatory clearance, or proven clinical outcomes. Study design, datasets, model thresholds, validation criteria, and deployment decisions will be finalized in consultation with qualified clinical, statistical, data-governance, and regulatory experts and will be supported by the results of the research.</p>

</main>
</body>
</html>
