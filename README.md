# Email Analysis (Phishing)

## Objective

Analyze a suspected phishing email by examining its headers, sender, links, attachments, and other indicators to determine whether it is malicious, identify indicators of compromise (IOCs), and document the findings using a structured SOC investigation process.

### Skills Learned

- Analyze suspicious phishing emails.
- Identify malicious links and attachments.
- Verify sender legitimacy and email authenticity.
- Extract and document Indicators of Compromise (IOCs).

### Tools Used

- HxD to inspect email attachments and view raw file contents in hexadecimal.
- Gary Kessler File Signatures to verify a file's true type using file signatures rather than its extension.
- 7-Zip to extract and examine compressed email attachments.
- Notepad++ to perform the analyses.

## Steps

<img width="1022" height="787" alt="Begining of phishing project" src="https://github.com/user-attachments/assets/8eb44c93-ca78-47d3-b312-9088ff05f6ff" />

Ref 1: Begining of phishing project.

<img width="1005" height="688" alt="opening file with edit++" src="https://github.com/user-attachments/assets/98c0b346-3709-4b1e-8f4d-8272326aacd7" />

Ref 2: Opening file with edit++.

<img width="927" height="16" alt="Microapple doesnt know who 93 99 104 210" src="https://github.com/user-attachments/assets/f2dcd4b9-76df-4103-b310-3a98d7c97d2f" />

Ref 3: Microapple doesnt know who 93.99.104.210.

<img width="569" height="192" alt="From and reply to field are different mails" src="https://github.com/user-attachments/assets/54d2346f-d7af-45aa-a4ab-3abe047caf49" />

Ref 4: From and reply to field are different mails.

<img width="759" height="254" alt="first bound message in base 64" src="https://github.com/user-attachments/assets/9dd09c90-eb05-41d8-9da7-6b40990a0eec" />

Ref 5: First bound message in base 64.

<img width="1020" height="730" alt="saving decoded email" src="https://github.com/user-attachments/assets/e90ed3d0-4212-474c-a4b1-93b02e7643c4" />

Ref 6: Saving decoded email.

<img width="747" height="464" alt="The email mentions an attachment sent" src="https://github.com/user-attachments/assets/4196b81a-eea8-47ba-a256-2f2f2ac1b339" />

Ref 7: The email mentions an attachment sent.

<img width="621" height="61" alt="the attachment" src="https://github.com/user-attachments/assets/7d5b0694-ad26-4bee-9bf8-e6fb3facebf7" />

Ref 8: The attachment.

<img width="1020" height="763" alt="decoding and saving attachment file" src="https://github.com/user-attachments/assets/d25372ba-60e0-4267-b48c-588d51964ec3" />

Ref 9: Decoding and saving attachment file.

<img width="783" height="580" alt="extracted attachment" src="https://github.com/user-attachments/assets/7c971f52-ffaa-49b0-9ba2-dfd1e97d3fd1" />

Ref 10: Extracted attachment.

<img width="746" height="700" alt="dragged the first attachment into hxd  DaughtersCrowns" src="https://github.com/user-attachments/assets/0c89bd62-dbe6-4f26-90d1-268487b56ad1" />

Ref 11: Dragged the first attachment into hxd. DaughtersCrowns.

<img width="1016" height="761" alt="on gray kesslers web it shows that it is a jpeg file" src="https://github.com/user-attachments/assets/cde7fe01-0605-4ecb-944f-f73592314290" />

Ref 12: On gray kesslers web it shows that it is a jpeg file.

<img width="802" height="720" alt="renamed the file name to end with jpeg" src="https://github.com/user-attachments/assets/783baad2-7b39-4e91-9884-b7339ab1bcda" />

Ref 13: Renamed the file name to end with jpeg.

<img width="774" height="704" alt="moving onto goodjob major" src="https://github.com/user-attachments/assets/cdf7aab9-e732-45d0-b8ce-a2bad8664a5d" />

Ref 14: Moving onto goodjob major.

<img width="1015" height="768" alt="this is a pdf" src="https://github.com/user-attachments/assets/1d5bd210-e4b7-4920-9a16-612d7ab0fa38" />

Ref 15: This is a pdf.

<img width="1014" height="730" alt="after renaming goodjobmajor to a pdf this is what comes up" src="https://github.com/user-attachments/assets/0453fcfe-f1ab-4f97-a93d-865d1ea2dffa" />

Ref 16: After renaming goodjobmajor to a pdf this is what comes up.

<img width="1023" height="785" alt="this is an excel doc" src="https://github.com/user-attachments/assets/e3ad8a44-3526-4a21-ae01-b3c38fdff974" />

Ref 17: This is an excel doc.

<img width="994" height="445" alt="renamed file" src="https://github.com/user-attachments/assets/84e648be-42e6-4d35-94d3-fee9dd353f44" />

Ref 18: Renamed file.

<img width="1278" height="853" alt="sheet 1 " src="https://github.com/user-attachments/assets/d078c218-4a4b-4999-8af1-c94201ff06df" />

Ref 19: sheet 1.

<img width="1479" height="840" alt="clearing format on sheet 3 to see if there are any hidden messages" src="https://github.com/user-attachments/assets/6f5c162f-a394-468d-a3c0-aef0192b5276" />

Ref 20: Clearing format on sheet 3 to see if there are any hidden messages.

<img width="1106" height="456" alt="base 64 line appears on sheet 3" src="https://github.com/user-attachments/assets/36d787b3-f290-4018-b4a6-2047ded6f9c2" />

Ref 21: Base 64 line appears on sheet 3.

<img width="1492" height="587" alt="This is the decoded message" src="https://github.com/user-attachments/assets/c0995939-f873-4dec-b99a-5524b9221276" />

Ref 22: This is the decoded message.

Summary:

Milicious actor sent an email from "billjobs@microapple.com" to "themajoronearth@gmail.com with the subject "A hope to CoCanDa" 
on Jan,26,2021 at 01:41:18 EST.

The return path is set to "billjobs@microapple.com".

The reply to is "negeja3921@pashter.com". The milicious user used an email service called "emkei.cz". emkei.cz is a fake mailer.

The content of the email was a threat to the majoronearth demanding 1 billion in cash along with a zip with 3 files. 1 jpeg 1 pdf and 1 xcel file.


















