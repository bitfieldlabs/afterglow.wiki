This is the BOM for PCB v1.1.


Writing on GitHub / Organizing information with tables
Organizing information with tables

You can build tables to organize information in comments, issues, pull requests, and wikis.
Creating a table

You can create tables with pipes | and hyphens -. Hyphens are used to create each column's header, while pipes separate each column. You must include a blank line before your table in order for it to correctly render.


| Component     | Description   | Link  | #  |Cost  |
| ------------- | ------------- | ----- | -- |----- |
| J137_IN, J137_OUT, J138_OUT | Molex Connector 1x9, 0.156" |  | 3 |  | 



* Reference,Value,Library,Library Ref
* J1,J137_IN_C,conn,Conn_01x09_Male
* J4,J137_OUT_C,conn,Conn_01x09_Male
* J5,J133_OUT_R,conn,Conn_01x09_Male
* F1,5A SB,device,Fuse
* J3,Conn_Power,conn,Conn_01x02
* R1-R8,1k,device,R
* U3,5V_Regulator,regul,LM7805_TO220
* C1,0.33,device,C_Small
* C2,0.1,device,C_Small
* RN4,10k,device,R_Network08
* Q1,2N3904,device,Q_NPN_EBC
* R10,10k,device,R
* Q9,FQP27P06,transistors,IRF9540N
* RN3,2k,device,R_Network08
* Q2,2N3904,device,Q_NPN_EBC
* R11,10k,device,R
* Q10,FQP27P06,transistors,IRF9540N
* Q3,2N3904,device,Q_NPN_EBC
* R12,10k,device,R
* Q11,FQP27P06,transistors,IRF9540N
* Q4,2N3904,device,Q_NPN_EBC
* R13,10k,device,R
* Q12,FQP27P06,transistors,IRF9540N
* Q5,2N3904,device,Q_NPN_EBC
* R14,10k,device,R
* Q13,FQP27P06,transistors,IRF9540N
* Q6,2N3904,device,Q_NPN_EBC
* R15,10k,device,R
* Q14,FQP27P06,transistors,IRF9540N
* Q7,2N3904,device,Q_NPN_EBC
* R16,10k,device,R
* Q15,FQP27P06,transistors,IRF9540N
* Q8,2N3904,device,Q_NPN_EBC
* R17,10k,device,R
* Q16,FQP27P06,transistors,IRF9540N
* Q17,FQP30N06L,transistors,IRF540N
* RN6,10k,device,R_Network08
* RN5,10k,device,R_Network08
* Q18,FQP30N06L,transistors,IRF540N
* Q19,FQP30N06L,transistors,IRF540N
* Q20,FQP30N06L,transistors,IRF540N
* Q21,FQP30N06L,transistors,IRF540N
* Q22,FQP30N06L,transistors,IRF540N
* Q23,FQP30N06L,transistors,IRF540N
* Q24,FQP30N06L,transistors,IRF540N
* U1,74LS165,74xx,74LS165
* U2,74LS165,74xx,74LS165
* RN1,390,device,R_Network08
* RN2,10k,device,R_Network08
* R9,220,device,R
* D1,LED,device,LED
* U5,74HC595,74xx,74HC595
* SW1,CFG,switches,SW_DIP_x04
* U6,74HC595,74xx,74HC595
* C3,0.33,device,C_Small
* J2,J133_IN_R,conn,Conn_01x09_Male
* D2,1N4004,device,D
* C4,1000uF,device,CP
* R18-R28,220,device,R
* J7,J138_OUT_C,conn,Conn_01x09_Male
* J6,J134_OUT_R,conn,Conn_01x09_Male
* J8,J135_OUT_R,conn,Conn_01x09_Male
* J9,136_OUT_C,conn,Conn_01x03_Male