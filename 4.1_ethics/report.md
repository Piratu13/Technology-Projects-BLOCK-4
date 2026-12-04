# Group Report — Industry Case Analysis

> Fill in every section. Be precise, cite where relevant, and keep it concise.

## 0) Group & Roles
- Group members: `Iurie`, `Uzma`, `Lamu`
- Roles (first half → second half):  
  - Research Lead: `Name` → `Uzma`  
  - Discussion Lead: `Name` → `Iurie`  
  - Scribe & Synthesiser: `Name` → `Lamu`

## 1) Case Summary (≤150 words)
- **Case title:** `CASE-3`
- **One-sentence summary:**
  
  HomeSphere must decide how to respond to a police request for smart-home
audio logs while considering legal obligations, family privacy, and trust.

- **Key context & facts (bullet points):**
  
  - Police requested 48 hours of audio logs following a burglary.
  - The devices process audio locally and upload recordings when a wake
    word is detected.
  - The company's terms describe access for service improvement and
    troubleshooting.
  - The owner is uncertain about sharing sensitive family conversations.
  - The request appears legally valid, but its scope requires review.
  - HomeSphere must consider full disclosure, limited disclosure, or challenging        the request.

## 2) Stakeholders
List primary and secondary stakeholders and their interests.
- **Primary:**
  
  - Device owner: Wants the burglary investigated while protecting
  private family conversations and retaining control over personal data.

  - Family members and visitors whose voices were recorded: Have
  privacy interests even if they did not purchase the device. Disclosure
  could expose sensitive conversations unrelated to the burglary.

  - Police investigators: Want relevant evidence to establish what
  happened and identify those responsible.

  - HomeSphere: Must assess the legal request, protect customer data,
  support legitimate investigations, and maintain customer trust.

- **Secondary:**
  - HomeSphere engineers and privacy team: Must determine what recordings
  exist, whether they can be accessed, and how any disclosure can be
  limited, secured, and documented.

  - Other HomeSphere customers: Could be affected by the precedent and
  may reconsider whether they trust smart-home recording devices.

  - Suspectsnd other peop ale mentioned in recordings: Have interests
  in accurate interpretation of evidence, privacy, and fair treatment.

  - Courts and data-protection regulators: May need to assess the
  request, resolve disputes, and oversee the handling of personal data.

  - The wider public: Has interests in effective policing, privacy
  inside the home, and responsible use of connected devices.

## 3) Issues Identified
- **Legal** (e.g., data protection, discrimination, safety, IP):
  
  - What jurisdiction applies, and is the police request legally binding?
  - What recordings and time period does the request actually cover?
  - What legal basis would permit or require disclosure?
  - How should unrelated personal information be handled?
  - Can HomeSphere notify the affected people or challenge the scope?
  - How should the recordings be preserved and transferred as evidence?

Conclusion:

  HomeSphere should verify whether the police request is legally binding and precisely what recordings it covers. It should establish a lawful basis, assess the necessity of disclosing the full 48 hours, and protect unrelated personal information where legally permitted. Any disclosure should be securely transferred and documented. The case’s statement that the request “appears valid” is insufficient to conclude that all recordings must be provided.

- **Ethical** (e.g., fairness, autonomy, accountability, transparency):
  
  - Balancing the investigation's potential benefits against intrusion
  into private family life.
  - Considering everyone recorded, including people who never agreed
  to use the device.
  - Assessing whether providing all 48 hours is proportionate.
  - Maintaining accountability for decisions about access and disclosure.
  - Addressing the tension between disclosure and the company's stated
  purposes of service improvement and troubleshooting.

Conclusion:

  HomeSphere should support the burglary investigation while protecting the privacy of everyone recorded. Providing all 48 hours should require a clear legal obligation or a justified, proportionate need. Where legally permitted, the company should disclose only relevant recordings, protect unrelated conversations, transfer evidence securely, and document its decision. This approach balances public safety, individual privacy, accountability and customer trust.

- **Social** (e.g., societal impact, accessibility, digital divide, public trust):  
  - The effect on public trust in smart-home devices.
  - The possibility that people change how they speak inside their homes
  because they fear future access to recordings.
  - The precedent for similar investigative requests.
  - The benefits of obtaining reliable evidence and supporting victims.
  - The risk of conversations being misunderstood when removed from context.

Conclusion:

  HomeSphere’s decision could influence how society trusts and uses smart-home devices. Sharing recordings may support victims and help solve crimes, but excessive disclosure could make people feel monitored inside their homes. A clear, proportionate approach that preserves the context of recordings would support investigations while protecting public trust and reducing the risk of unfair judgements.

Section 4 needs cite

## 4) Evidence from Sources
> Add brief notes + links. Prefer reputable sources (laws/regulations, ACM/IEEE codes, regulators, case law, academic articles, credible news).
- **Laws/Regulation:**

  - ICO — Sharing personal data with law enforcement: Explains how organisations can lawfully share information with police and when a court order creates a legal obligation. Relevant to checking whether HomeSphere must disclose the recordings.
ICO guidance

  - Human Rights Act 1998, Article 8: Protects private and family life. Police interference must be lawful, necessary and proportionate. Relevant to assessing access to private household conversations.
Article 8

- **Professional codes (ACM/IEEE):**
  
  ACM Code of Ethics, sections 1.6 and 1.7: Computing professionals should respect privacy and protect confidential information. These principles support careful assessment of police disclosure and protection against unnecessary exposure.
ACM Code of Ethics.

- **Similar cases / precedents:**  

  - Amazon Echo recordings in the James Bates investigation (2017): Amazon challenged police access before the owner consented to release. This illustrates the tension between investigative evidence and household privacy. It is a US comparison, rather than binding legal precedent in England and Wales.
  PBS report PBS News
  
- **Academic or news articles:**
  
  - FTC reporting on Alexa privacy enforcement (2023): The FTC described allegations concerning retention and deletion of children’s voice recordings. This demonstrates why recording practices and promises about personal data matter for accountability and trust. The case concerns privacy practices rather than police disclosure.

## 5) Analysis & Trade-offs
Address:
- Where does existing law provide clarity or constraints?  
- What ethical tensions remain after legal compliance?  
- Short- and long-term social consequences?

**Your analysis (8–12 bullet points):**

  - Sharing relevant recordings could help identify the burglar,
  support the victim and establish what happened.

  - Providing all 48 hours could reveal sensitive conversations
  involving family members and visitors unrelated to the crime.

  - Assuming England and Wales, HomeSphere must verify the legal
  authority and scope of the request before deciding what to share.

  - A binding order may require disclosure without the owner's
  consent. However, legal compliance still leaves ethical questions
  about protecting unrelated people and handling recordings responsibly.

  - A narrower disclosure could reduce privacy intrusion, but selecting
  short extracts could exclude useful evidence or remove context.

  - If the full period is legally required, HomeSphere should comply
  with the verified order or seek clarification or a lawful challenge
  where appropriate, rather than independently withholding material.

  - The company must establish which recordings actually exist.
  A request for 48 hours of logs does not mean the device recorded
  continuously or that HomeSphere can decrypt all stored information.

  - Disclosure beyond the stated purposes of troubleshooting and
  service improvement could weaken customer trust, even where lawful.

  - Routine acceptance of broad requests could normalise access to
  domestic recordings and discourage people from speaking freely
  around smart-home devices.

- Recording the reasons for disclosure, restricting access and using
  secure transfers would improve accountability and reduce the risk
  of misuse, while allowing legitimate investigative benefits.

## 6) Recommendation (4–6 bullets)
Each bullet should name the issue and the action, with brief justification.

  - **R1 — Verify legal authority:** HomeSphere should confirm the
  request's legal basis, binding status and exact scope before
  disclosure, ensuring that access is properly authorised.
  
  - **R2 — Limit unnecessary disclosure:** Seek agreement to provide
  relevant recordings where legally permitted. If a binding order
  requires all 48 hours, comply or pursue an appropriate legal
  challenge rather than independently withholding information.
  
  - **R3 — Preserve evidence and context:** Preserve available original
  recordings and relevant metadata without alteration. Document any
  extracts so that conversations are not presented misleadingly.
  
  - **R4 — Protect access and transfer:** Restrict access to authorised
  staff, use secure transfer methods and record what was disclosed,
  to whom and when.

## 7) Implementation Notes (optional, ≤120 words)
- Risks, mitigations, and any monitoring/assurance you propose.
  
  - HomeSphere should assign legal and privacy staff to verify the
request and document its scope. Engineers should establish which
recordings exist and whether they are accessible. Preserve original
recordings and metadata, restrict staff access, and keep an audit
trail of any extracts or disclosures. Use encrypted transfer and
confirm receipt by the authorised investigator. Review whether
affected people can be notified. Main risks include excessive
disclosure, loss of context and unauthorised access; mitigate these
through scope checks, contextual review and access controls.

## 8) Team Reflection (≤120 words)
  - What worked in collaboration and where you’d improve.
    
  - Our discussion helped us consider the interests of the police,
HomeSphere and everyone recorded. My initial view was to provide
all 48 hours of logs to support the investigation. After considering
privacy, proportionality and legal authority, I recognised that this
decision needs stronger justification. Reviewing sources helped
connect our opinions to evidence. We could improve our collaboration
by dividing research responsibilities earlier and recording the
reasons for our final recommendation more clearly.

### References

### References

1. Information Commissioner's Office (n.d.) *Sharing personal data
   with law enforcement authorities*. Available at:
   https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/data-sharing/sharing-personal-data-with-law-enforcement-authorities/
   (Accessed: 4 December 2026).

2. Association for Computing Machinery (2018) *ACM Code of Ethics
   and Professional Conduct*. Available at:
   https://www.acm.org/code-of-ethics
   (Accessed: 4 December 2026).

3. PBS NewsHour (2017) *Amazon releases Echo data in murder case,
   dropping First Amendment argument*. Available at:
   https://www.pbs.org/newshour/nation/amazon-releases-echo-data-murder-case-dropping-first-amendment-argument
   (Accessed: 4 December 2026).

4. Federal Trade Commission (2023) *FTC and DOJ charge Amazon with
   violating children's privacy law by keeping kids' Alexa voice
   recordings forever and undermining parents' deletion requests*.
   Available at:
   https://www.ftc.gov/news-events/news/press-releases/2023/05/ftc-doj-charge-amazon-violating-childrens-privacy-law-keeping-kids-alexa-voice-recordings-forever
   (Accessed: 4 December 2026).
