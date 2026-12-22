# automatic-light-fan-control
An Arduino-based PIR Motion Detection System that detects human movement and automatically controls an LED. The system uses a PIR sensor to detect motion, turns the LED ON when movement is detected, and OFF when no motion is present. Includes Serial Monitor output for real-time status updates.
AUTOMATIC FAN AND LIGHT
A MINI PROJECT REPORT
Nitesh S (26EC201)
Rathish S (26EC238)
Jaganeesh G (26CS157)
Ajay Raj MS 26AD187
Dharun B 26AD036
Submittedby
BACHELOROFENGINEERING
in
ELECTRONICS AND COMMUNICATION ENGINEERING
KPRINSTITUTEOF ENGINEERING ANDTECHNOLOGY
(AUTONOMOUS)
ARASUR, COIMBATORE 641 407
ANNA UNIVERSITY : CHENNAI 600025
ii
BONAFIDE CERTIFICATE
Certified that this project report titled "AUTOMATIC LIGHT AND FAN
Certified that this project report titled "AUTOMATIC FAN AND LIGHT" is the
Certified that this project report titled “AUTOMATIC FAN AND LIGHT” is the bonafide
CONTROLLING SYSTEM" is the bonafide work of "Nitesh S, Rathish S,
bonafide work of "Nitesh S, Rathish S,
work of Nitesh S, Rathish S, Jaganeesh G, Ajay Raj MS, and Dharun B, who carried out the
Jaganeesh G, Ajay Raj MS, Dharun B" who carried out the project work under
project work under my supervision.
my supervision.
SIGNATURE SIGNATURE
Dr. SHANMUGARAJA T, Ph.D. Dr. Ragavi, Ph.D.
PROFESSOR AND ASSISTANT PROFESSOR III,
HEAD OF THE DEPARTMENT, SUPERVISOR,
Department of General Engineering,
Department of General
Engineering,
KPR Institute of Engineering and
KPR Institute of Engineering and
Technology, Arasur,
Coimbatore – 641 407.
Technology, Arasur,
Coimbatore – 641 407.
Submitted for Miniproject evaluation conducted on …04.12.2026…….
Recommended for STRIDE Score ……..……………..
Name & Signature
SKILL OFFICER Dr.
DANIEL SUSAI J A
ASSISSTANT PROFESSOR I,
MECHANICAL ENGINEERING.
iii
ACKNOWLEDGMENT
We express our sincere thanks and profound gratitude to Dr. K. P. Ramasamy,
Chairman, and Ms. Gayathri Anandakrishnan, Secretary, KPR Group of
Institutions, for providing an excellent academic environment and for their
visionary leadership and unwavering support for research and innovation.
We are deeply grateful to Dr. M. Akila, Principal, KPR Institute of Engineering
and Technology, for her esteemed guidance and for fostering a culture of
academic excellence.
We are especially thankful to Dr. SHANMUGARAJA T, Ph.D., Professor and Head,
Department of General Engineering, for her support. We owe our deepest gratitude for our
project supervisor, Dr. Ragavi, Ph.D., Assistant Professor III, Department of
Mechanical Engineering, whose expert guidance, immense patience, and constant
encouragement have been the cornerstones of this endeavour.
We also extend our heartfelt thanks to our beloved family, faculty members,
supporting staffs and friends for their unwavering support and motivation.
Nitesh S (26EC201)
Rathish S (26EC238)
Jaganeesh G (26CS157)
Ajay Raj MS (26AD187)
Dharun B (26AD036)
