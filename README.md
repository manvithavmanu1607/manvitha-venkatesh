# manvitha-venkatesh
AI in Healthcare refers to the use of artificial intelligence technologies to assist doctors, nurses, and healthcare systems in providing better medical care.

1. Abstract: A Synergy of Revolutions
The healthcare sector is currently at the intersection of two technological revolutions: generative AI and additive manufacturing. This synergy is driving a shift from a "one-size-fits-all" medical model to one that is highly individualised, predictive, and efficient. By synthesising foundational research, the report argues that precision medicine can be achieved through carefully designed AI inputs and on-demand fabrication of drug delivery systems. However, the successful integration of these technologies into clinical practice is entirely dependent on a clear understanding of their applications and the unwavering application of ethical governance.
2. Foundational Technology: Medical NLP and Prompt Engineering
A significant portion of the sources is dedicated to the evolution and application of Large Language Models (LLMs) in medicine.
The Evolution of LLMs
The field of natural language processing underwent a paradigm shift in 2018 with the introduction of models like BERT (Bidirectional Encoder Representations from Transformers), which captured context by processing text bidirectionally, and the Text-to-Text Transfer Transformer (T5), which unified all NLP tasks into a single framework. This was followed by the GPT series, which evolved from GPT-1 to GPT-4, eventually gaining the ability to generate human-like text through supervised and reinforcement learning with human feedback.
The Role of Prompt Engineering
Because fine-tuning massive models on medical datasets is costly and time-consuming, prompt engineering has emerged as a more efficient alternative. It involves designing and optimising inputs to steer LLMs toward specialized medical tasks using "few-shot" or "zero-shot" learning. This allows the models to adapt to new clinical scenarios with minimal labelled data.
Key Applications in Medical NLP
According to the review by Wang et al., there are several critical applications for prompt engineering in healthcare:
• Classification: Eliciting specific diagnoses or categories from a model, such as identifying a "thymoma" from scan results.
• Generation: Creating clinical narratives, case reports, or draft research papers by providing simple prompts like "Here is a possible case report".
• Detection: Locating entities or anomalies within data, such as instructing a model to find abnormal findings in CT images.
• Augmentation: Expanding training datasets by generating semantically consistent medical examples to improve the performance of other classifiers.
• Question Answering: Directly querying a model for medical facts, such as identifying the year radiocontrast was invented (1923).
• Inference: Testing a model's clinical reasoning by asking it to explain the relationship between medical variables and its diagnostic process.
3. Foundational Technology: 3D Printing for Personalised Pharmaceuticals
The second pillar of this transformation is additive manufacturing, which allows for the on-demand creation of pharmaceuticals tailored to the specific needs of an individual patient.
The Manufacturing Process
The sources highlight Fused Deposition Modelling (FDM) as a prevalent technique. This involves:
1. Digital Design: Creating a 3D geometry using CAD software.
2. Slicing: Dividing the model into 2D layers to generate machine-readable G-code.
3. Manufacturing: Using Hot-Melt Extrusion (HME) to produce drug-loaded polymer filaments, which the FDM printer then deposits layer-by-layer to build a tablet.
Case Study: Personalised Carbamazepine (CBZ) Tablets
A study by Huang et al. serves as a practical example of this technology. Researchers created a tablet with a 12.0 mm diameter and 5.0 mm height using a hydrophilic polymer matrix. The process involved:
• Formulation: Blending Carbamazepine (CBZ) with polymers HPMC AS and HPC-EF to create a stable amorphous solid dispersion (ASD).
• Optimisation: Using a Box-Behnken design to systematically investigate how printing parameters—specifically printing speed, fan speed, and platform temperature—affected the drug's release kinetics.
• Controlled Release: By adjusting these parameters, the researchers could precisely control the time required for 50% of the drug to be released (t50%) and the total amount released at the four-hour mark (Q4h).
4. Advantages of Integrated Medical Technologies
The sources list several transformative benefits of these combined technologies:
• Precision and Customisation: 3D printing allows for patient-specific doses, breaking free from the fixed-dose limitations of commercial formulations. It enables "lot size of one" manufacturing.
• Clinical Efficiency: AI virtual assistants can significantly reduce diagnostic times—in some cases to as little as 15 seconds—while maintaining high patient satisfaction (up to 80%).
• Enhanced Diagnostics: AI tools like Aidoc for radiology and Woebot for mental health improve diagnostic precision and predictive analytics.
• Interconnectivity (Medical 4.0): The integration of 5G, IoT, and Cloud Computing allows for diverse applications such as drones for vaccine delivery, nanomedicine for targeted therapy, and Digital Twins to simulate patient responses.
5. Disadvantages and Implementation Challenges
Despite the potential, the sources identify significant risks and barriers to adoption:
• Ethical and Technical Risks: AI systems can suffer from "hallucinations" (generating false information) and algorithmic bias, which can exacerbate health disparities for marginalized groups.
• Data Security: The use of AI raises critical concerns regarding the protection of Protected Health Information (PHI) and the need for HIPAA compliance. Systems are also vulnerable to cyberattacks and techniques like prompt injection.
• Human Factors: There is a notable risk of job displacement for healthcare personnel. Furthermore, AI cannot replicate the empathetic relationship between a provider and a patient, and it must not be allowed to encroach upon the autonomy of clinicians or patients.
• Quality Control: On-demand printing raises complex questions regarding accountability for device performance and quality control.
6. The GREAT PLEA Ethical Framework
To navigate these risks, the report proposes the "GREAT PLEA" framework, which adapts established military AI principles for the healthcare sector. The nine principles are:
• Governability: Ensuring humans can disengage or deactivate AI systems to prevent harm.
• Reliability: Ensuring the system remains safe, secure, and effective throughout its lifecycle.
• Equity: Mitigating bias to ensure a fair opportunity for all to reach their highest level of health.
• Accountability: Maintaining human oversight so responsibility for clinical decisions can be traced to individuals.
• Traceability: Documenting data and processes to ensure development is transparent.
• Privacy: Protecting confidential patient information from breaches and attacks.
• Lawfulness: Adhering to national and international regulations, including intellectual property and cybersecurity laws.
• Empathy: Ensuring AI remains a tool that supports, rather than replaces, the human emotional connection in care.
• Autonomy: Protecting the ability of patients and clinicians to make decisions based on their own values.
7. Conclusion and Future Outlook
The report concludes that the integration of generative AI and additive manufacturing represents a paradigm shift toward a data-driven future for medicine. While prompt engineering unlocks the potential of LLMs for complex tasks, 3D printing provides the physical mechanism for delivering personalised care.
Future Directions include:
• AI Development: Moving toward automated prompt engineering and multi-modal integration that combines text, images, and speech.
• Manufacturing Advances: Refining 3D printing for real-time control over drug release and creating multi-functional tablets that combine multiple drugs with different release profiles.
• Ethical Evolution: Moving from theoretical principles to practical standards and validated evaluation metrics for algorithmic fairness and system empathy.
Ultimately, the sources emphasize that the vast potential for improving human health will only be realized through sustained, cross-disciplinary collaboration between medical professionals, engineers, and data scientists, all working within a shared ethical framework. The report suggests that the "GREAT PLEA" framework provides the necessary guardrails for this transition to ensure that these technologies are developed in a manner that is fundamentally human-centered.
