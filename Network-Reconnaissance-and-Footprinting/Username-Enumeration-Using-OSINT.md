
<div>
  <h2>OSINT and Username Enumeration Using Sherlock</h2>

  <p>
    To begin the reconnaissance activity, I used Sherlock (an OSINT tool that searches across multiple online platforms to identify accounts using a specified username) to identify publicly 
    available accounts associated with the target username, <code>nahamsec</code>. 
    Nahamsec or otherwise know as Ben Sadeghipour, is a  ethical hacker, bug bounty hunter, and cybersecurity educator recognized for his work on reconnaissance methodologies and web application security. 
    I wanted to practice passive footprinting on a realistic target without crossing any legal or ethical lines, so I used a public figure in the security community whose public assets are already openly documented.
  </p>

  <p>
    Now back to the lab, after installing Sherlock in Kali Linux, I executed the command with the target username to initiate the search.
    As a result, the output returned 73 potential username matches across various platforms, including Reddit, Instagram, Snapchat and other websites.
  </p>
  <img width="940" height="524" alt="image" src="https://github.com/user-attachments/assets/6437f01d-8dfe-4f22-956a-ee60245ffea2" />
  <img width="940" height="674" alt="image" src="https://github.com/user-attachments/assets/11001e37-a976-4658-97fe-5673dd26c888" />
  <img width="940" height="414" alt="image" src="https://github.com/user-attachments/assets/4f49a097-80a8-4058-9d6d-68e7078ca2b1" />
  <br><br>

  <p>
     Although the tool returned 73 matches, not all of them are guaranteed to be accurate. 
    To verify the results, I selected five profiles such as Instagram, Medium, LinkedIn, TryHackMe, and SlideShare for a closer investigation. 
  </p>
  <ol>
    <li>Instagram: </li>
    <img width="940" height="425" alt="image" src="https://github.com/user-attachments/assets/c3f82b97-6aa6-4a88-90be-a255598e86f2" /> <br><br>
    <li>Medium: </li>
    <img width="940" height="423" alt="image" src="https://github.com/user-attachments/assets/c5de7070-8d37-489b-aa49-7d0bad3a8203" /> <br><br>
    <li>LinkedIn: </li>
    <img width="940" height="432" alt="image" src="https://github.com/user-attachments/assets/67367e5b-3c0f-4d2f-a1de-2dbc686e4ccb" /> <br><br>
    <li>TryHackMe: </li>
    <img width="940" height="423" alt="image" src="https://github.com/user-attachments/assets/3e7aa7ef-1643-4229-9ce2-41de39baa569" /> <br><br>
    <li>SlideShare: </li>
    <img width="940" height="425" alt="image" src="https://github.com/user-attachments/assets/3f5cbd5f-c52b-4abf-8a88-05d65f960632" />
  </ol>
  
  <p>
    Upon reviewing the profiles, I found that although all five accounts used the username <code>nahamsec</code>, there was insufficient information to confirm that every account genuinely belonged to the intended target.
    For example, the TryHackMe and SlideShare profiles contained limited identifying information, such as profile descriptions, photographs or links to other accounts. 
    Without additional evidence, it would be inappropriate to assume that these accounts belonged to the same person.
    This brought light to one of the limitations of automated OSINT tools which is: <strong>matching usernames do not necessarily confirm identity or account ownership.</strong>
  </p>

  <p>
    Finally just another disclaimer that: Sherlock should only be used for legitimate purposes, such as authorized security assessments and research involving publicly available information as such. 
    Using these tools to stalk, harass or expose someone's private information would raise serious ethical and privacy concerns.
  </p>
</div>
<br>
