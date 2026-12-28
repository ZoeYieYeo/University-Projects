<h1>HTTP Response Header Analysis</h1>

<div>
  <h2>Overview</h2>
  <p>
    This investigation focuses on analysing HTTP response headers using OWASP ZAP to identify information disclosed by a web server. 
    HTTP response headers can reveal details about the underlying server technology, software versions, and resource modification dates.
    This information is useful during the reconnaissance phase of a security assessment, as it helps identify potential areas of exposure that may require further investigation.
  </p>
</div>

<div>
  <h2>Tools Used</h2>
  <table>
    <thead>
      <tr>
        <td>Tools</td>
        <td>Details</td>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>OWASP ZAP (Zed Attack Proxy)</td>
        <td>Used to intercept and inspect HTTP requests and responses.</td>
      </tr>
      <tr>
        <td>Kali Linux</td>
        <td>Operating system used to run OWASP ZAP.</td>
      </tr>
    </tbody>
  </table>
</div>

<div>
  <h2>Investigation Methodology</h2>
  <ol>
    <li>Launched OWASP ZAP in Kali Linux.</li>
    <li>Accessed the target website and captured its HTTP traffic.</li>
    <li>Selected the relevant HTTP request from the History tab.</li>
    <li>Opened the Response panel to inspect the server's HTTP response.</li>
    <li>Examined the response headers to identify the server information and resource modification date.</li>
  </ol>  
</div>

<div>
  <h2>Findings</h2>
  <p>Based on the HTTP response headers captured in OWASP ZAP, the following information was identified:</p>
  <img width="940" height="218" alt="image" src="https://github.com/user-attachments/assets/97afdd14-bad0-401b-91fd-4aabc86ba4fa" />
  <br><br>
  
  <table>
    <thead>
      <tr>
        <td>Header</td>
        <td>Identified Value</td>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>Server</td>
        <td>Apache/2.2.14</td>
      </tr>
      <tr>
        <td>Last-Modified</td>
        <td>Fri, 31 Jul 2015 02:55:52 GMT</td>
      </tr>
    </tbody>
  </table>
</div>

<div>
  <h2>Security Analysis</h2>
  The server header reveals that the target is running Apache HTTP Server version 2.2.14. 
  This information can be used to investigate publicly documented vulnerabilities associated with the identified version. 
  An attacker could use this information to determine whether the server may be running outdated software with known security weaknesses.
  Additionally, the Last-Modified header indicates that the requested resource was last modified on 31 July 2015. 
  An older modification date may warrant further investigation to determine whether the resource or associated application components are still maintained.
  However, these headers alone do not confirm that the server is vulnerable or that the website is no longer maintained. 
  Further investigation would be required to validate the server version, identify applicable vulnerabilities, and assess the actual security impact.
</div>

<div>
  <h2>Conclusion</h2>
  <p>
    In conclusion, this investigation demonstrates how HTTP response headers can expose useful technical information about a web server. 
    Identifying server software, version information, and resource modification dates helps security analysts build an initial understanding of the target environment.
    It also highlights the importance of reviewing information disclosed through HTTP responses as part of the reconnaissance and attack surface assessment process.
  </p>
</div>
