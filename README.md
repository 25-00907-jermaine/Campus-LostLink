<div align="center">

<h1>⌘ Campus LostLink</h1>

<p><em>"Lost happens. Found starts here."</em></p>

<p>
  <img src="https://img.shields.io/badge/Course-OOP%20101-18483d?style=for-the-badge&labelColor=f7f7f0" alt="Course: OOP 101" />
  <img src="https://img.shields.io/badge/Section-CS--2103-18483d?style=for-the-badge&labelColor=f7f7f0" alt="Section: CS-2103" />
  <img src="https://img.shields.io/badge/A.Y.-2026--2027-203e35?style=for-the-badge&labelColor=d9ec8d" alt="Academic Year: 2026-2027" />
  <img src="https://img.shields.io/badge/Semester-1st%20Semester-203e35?style=for-the-badge&labelColor=d9ec8d" alt="Semester: 1st Semester" />
</p>

<p>
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white" alt="HTML5" />
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white" alt="CSS3" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=203e35" alt="Vanilla JavaScript" />
  <img src="https://img.shields.io/badge/Java-25-18483d?style=flat-square&logo=openjdk&logoColor=d9ec8d" alt="Java 25" />
  <img src="https://img.shields.io/badge/Spring%20Boot-4.2.0-6DB33F?style=flat-square&logo=springboot&logoColor=white" alt="Spring Boot" />
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL" />
</p>

<p>
  <a href="#-project-overview">Overview</a> &bull;
  <a href="#-users-can">Features</a> &bull;
  <a href="#-oop-principles-applied">OOP Principles</a> &bull;
  <a href="#-uml-diagram">UML Diagram</a> &bull;
  <a href="#-project-structure">Project Structure</a> &bull;
  <a href="#-how-to-run-the-program">How to Run</a> &bull;
  <a href="#-team-members">Team</a>
</p>

</div>

<hr />

<h2 id="-project-overview">🌿 Project Overview</h2>

<p>
  <strong>Campus LostLink</strong> is a campus-based lost-and-found web application built for students and campus staff. Misplacing everyday essentials like tumblers, wallets, IDs, or notebooks happens often around campus, and finding them usually means scrolling through scattered social media posts or asking around different buildings.
</p>

<p>
  Campus LostLink brings those reports together into one clean, organized campus noticeboard. Visitors can post lost or found items with photos and contact details, search and filter listings by category or reporter name, and track when belongings have been returned or claimed. The application combines a responsive <strong>HTML5, CSS3, and Vanilla JavaScript</strong> frontend with a <strong>Java Spring Boot</strong> backend and <strong>MySQL</strong> database.
</p>

<hr />

<h2 id="-users-can">✨ Users Can</h2>

<ul>
  <li><strong>Report a Lost Item</strong> — Post details about a misplaced item directly to the campus noticeboard.</li>
  <li></li><strong>Report a Found Item</strong> — List an item found around campus so its rightful owner can identify and recover it.</li>
  <li><strong>Add Complete Item Information</strong> — Include the item name, category (<em>Personal items, Electronics, School essentials, Clothing, Other</em>), location, date lost/found (validated against <code>Asia/Manila</code> time so future dates are rejected), description, and handover/contact instructions.</li>
  <li><strong>See Who Posted Each Report</strong> — Every report requires the reporter's name in the <strong>Your name</strong> field and clearly displays <code>Posted by: [Name]</code> on report cards and in the report details modal.</li>
  <li><strong>Upload and Inspect Item Photos</strong> — Attach an optional JPG, PNG, or WebP photo (up to 5 MB) stored on the server, and click any uploaded image on a card or in report details to open a <strong>full-size image viewer (lightbox)</strong> without cropping.</li>
  <li><strong>View Live Report Counters</strong> — See real-time <strong>Total Reports</strong>, <strong>Lost Reports</strong>, and <strong>Found Reports</strong> statistics calculated directly from the database on both the homepage and the noticeboard.</li>
  <li><strong>Browse Four Organized Sections</strong> — Switch cleanly between <strong>All items</strong> (active Lost and Found reports), <strong>Lost</strong> (active Lost only), <strong>Found</strong> (active Found only), and <strong>Returned / Claimed</strong> (completed reports).</li>
  <li><strong>Search, Filter, and Sort Reports</strong> — Search within the selected section by item name, location, description, category, or reporter's name, filter by category, and sort by newest or oldest.</li>
  <li><strong>View Possible Connections</strong> — Automatically see suggested opposite-type open reports in the same category when viewing an active report's details.</li>
  <li><strong>Mark a Lost Item as Returned</strong> — Report owners can mark their active Lost report as <strong>Returned</strong> (moving it to <em>Returned / Claimed</em>).</li>
  <li><strong>Mark a Found Item as Claimed</strong> — Report owners can mark their active Found report as <strong>Claimed</strong> (moving it to <em>Returned / Claimed</em>).</li>
  <li><strong>Reopen, Edit, or Delete Own Reports</strong> — Report owners can reopen completed reports back to active listings, edit details/photos, or delete their own reports. Management actions are automatically restricted to the original submitting browser using silent per-report SHA-256 ownership keys verified by the backend.</li>
</ul>

<hr />

<h2 id="-oop-principles-applied">🧩 OOP Principles Applied</h2>

<p>
  Campus LostLink is designed around the four fundamental Object-Oriented Programming principles. Its core object model lives in the <strong>Java Spring Boot backend</strong> (<code>backend/src/main/java/campus_lostlink/</code>), complemented by structured object mapping and modular helper functions in the <strong>JavaScript frontend</strong> (<code>script.js</code>).
</p>

<table>
  <thead>
    <tr>
      <th align="left">OOP Principle</th>
      <th align="left">How It Is Applied in Campus LostLink</th>
      <th align="left">Actual Files &amp; Implementations</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Encapsulation</strong></td>
      <td>
        All report attributes are declared <code>private</code> so external code cannot directly alter or corrupt object state. Access goes through validated getters, setters, and domain methods—for example, <code>Item.setPostedBy()</code> trims whitespace, <code>Item.updateStatus()</code> validates values through <code>ReportStatus.fromString()</code>, and <code>ownerTokenHash</code> is hidden from JSON responses with <code>@JsonIgnore</code>. Internal helper logic such as photo magic-byte validation, SHA-256 key hashing, and status transition checks are kept <code>private</code> inside their respective services. In <code>script.js</code>, report data is normalized into structured report objects via <code>mapBackendItem()</code>, and local ownership keys are encapsulated behind dedicated helper functions (<code>getReportOwnerKey</code>, <code>saveReportOwnerKey</code>, <code>removeReportOwnerKey</code>).
      </td>
      <td>
        <code>Item.java</code><br />
        <code>ItemRequest.java</code><br />
        <code>PhotoStorageService.java</code><br />
        <code>OwnerTokenService.java</code><br />
        <code>LostAndFoundManager.java</code><br />
        <code>script.js</code>
      </td>
    </tr>
    <tr>
      <td><strong>Abstraction</strong></td>
      <td>
        Unnecessary implementation details are hidden behind clean contracts. <code>Item</code> is declared an <code>abstract class</code> with <code>public abstract String getType()</code>, preventing generic, untyped reports from being instantiated. <code>ItemService</code> is a Java <code>interface</code> defining high-level operations (<code>addItem</code>, <code>viewItems</code>, <code>searchItems</code>, <code>updateStatus</code>, <code>updateItem</code>, <code>deleteItem</code>, <code>verifyOwnership</code>) so <code>LostLinkController</code> does not need to know how hashing, status validation, or photo cleanup work internally. Likewise, <code>ItemRepository</code> abstracts away raw SQL/JDBC operations through Spring Data JPA, and <code>script.js</code> abstracts HTTP and DOM work behind focused functions like <code>loadBackendReports()</code> and <code>updateReportStatus()</code>.
      </td>
      <td>
        <code>Item.java</code> (<code>abstract</code>)<br />
        <code>ItemService.java</code> (<code>interface</code>)<br />
        <code>ItemRepository.java</code> (<code>interface</code>)<br />
        <code>script.js</code>
      </td>
    </tr>
    <tr>
      <td><strong>Inheritance</strong></td>
      <td>
        Inheritance is implemented directly in the Java backend. Both <code>LostItem</code> and <code>FoundItem</code> use <code>extends Item</code> to inherit all shared attributes (<code>itemId</code>, <code>itemName</code>, <code>category</code>, <code>description</code>, <code>location</code>, <code>dateReported</code>, <code>status</code>, <code>imagePath</code>, <code>contact</code>, <code>postedBy</code>, <code>ownerTokenHash</code>) and shared methods without code duplication, calling <code>super(...)</code> in their constructors. JPA maps this hierarchy to the MySQL <code>items</code> table using Single-Table Inheritance (<code>@DiscriminatorValue("LOST")</code> and <code>@DiscriminatorValue("FOUND")</code>). Custom exceptions (<code>ResourceNotFoundException</code>, <code>ForbiddenOperationException</code>) extend <code>RuntimeException</code>, and <code>ItemRepository</code> extends <code>JpaRepository&lt;Item, Long&gt;</code>. <em>(Note: The frontend <code>script.js</code> uses plain normalized JS objects rather than ES6 class inheritance.)</em>
      </td>
      <td>
        <code>Item.java</code> (Parent)<br />
        <code>LostItem.java</code> (Child)<br />
        <code>FoundItem.java</code> (Child)<br />
        <code>ResourceNotFoundException.java</code><br />
        <code>ForbiddenOperationException.java</code><br />
        <code>ItemRepository.java</code>
      </td>
    </tr>
    <tr>
      <td><strong>Polymorphism</strong></td>
      <td>
        Both <strong>runtime polymorphism</strong> and <strong>compile-time polymorphism</strong> are implemented in the backend:
        <br /><br />
        <strong>1. Method Overriding (Runtime):</strong> <code>LostItem</code> and <code>FoundItem</code> both <code>@Override</code> <code>getType()</code> (returning <code>"Lost"</code> vs. <code>"Found"</code>) and <code>displayDetails()</code>. This lets <code>ItemRepository</code>, <code>ItemService</code>, and <code>LostAndFoundManager</code> process both subclasses uniformly as <code>Item</code> or <code>List&lt;Item&gt;</code> while executing the correct subclass method at runtime. <code>LostLinkController</code> also references the <code>ItemService</code> interface while Spring supplies <code>LostAndFoundManager</code> at runtime.
        <br /><br />
        <strong>2. Method &amp; Constructor Overloading (Compile-Time):</strong> <code>ItemService</code> and <code>LostAndFoundManager</code> overload <code>searchItems(String keyword)</code> and <code>searchItems(String type, String category, String status, String keyword)</code>. <code>Item</code>, <code>LostItem</code>, and <code>FoundItem</code> also provide overloaded constructors with different parameter lists.
      </td>
      <td>
        <code>Item.java</code><br />
        <code>LostItem.java</code><br />
        <code>FoundItem.java</code><br />
        <code>ItemService.java</code><br />
        <code>LostAndFoundManager.java</code><br />
        <code>LostLinkController.java</code>
      </td>
    </tr>
  </tbody>
</table>

<hr />

<h2 id="-uml-diagram">📐 UML Diagram</h2>
 <img width="2540" height="2842" alt="mermaid-diagram" src="https://github.com/user-attachments/assets/e70a7551-27e8-4ecd-ae51-6ab4766eed25" />
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 2540.2780000000002 2841.8" width="2540.2780000000002" height="2841.8" style="--bg:#18181B;--fg:#F4F4F5;--line:#71717A;--muted:#A1A1AA;--surface:#27272A;--border:#3F3F46;background:var(--bg)">


<div align="center">
  <p><em>Figure 1: Campus LostLink UML Class Diagram</em></p>
</div>

<p align="center">
  The UML Class Diagram above illustrates the actual object-oriented structure of Campus LostLink, including its abstract parent entity (<code>Item</code>), concrete subclasses (<code>LostItem</code> and <code>FoundItem</code>), enumerations (<code>ReportType</code> and <code>ReportStatus</code>), DTO (<code>ItemRequest</code>), service interface and implementations (<code>ItemService</code>, <code>LostAndFoundManager</code>, <code>OwnerTokenService</code>, <code>PhotoStorageService</code>), JPA repository (<code>ItemRepository</code>), REST controller (<code>LostLinkController</code>), and custom exception handling classes along with their inheritance, realization, association, and dependency relationships.
</p>

<hr />

<h2 id="-project-structure">📁 Project Structure</h2>

```text
Campus_LostLink/
├── index.html                                    # Homepage with hero section, 3-step guide, live stats, and recent reports
├── board.html                                    # Main noticeboard with stats, 4 filter tabs, search, modals, and lightbox
├── style.css                                     # Complete styling, green & cream theme, responsive grid/flex, and animations
├── script.js                                     # Frontend logic: Fetch API calls, filtering, validation, lightbox, owner keys
├── Dockerfile                                    # Multi-stage Docker configuration for containerized deployment
├── README.md                                     # Project documentation
├── database/
│   └── campus_lostlink.sql                       # MySQL script to create the `campus_lostlink` database and `items` table
└── backend/
    ├── pom.xml                                   # Maven configuration and Spring Boot / MySQL / JPA dependencies
    ├── mvnw / mvnw.cmd                           # Maven Wrapper scripts for running builds and tests locally
    ├── uploads/                                  # Server-side storage folder for uploaded item photos
    └── src/
        ├── main/
        │   ├── java/campus_lostlink/
        │   │   ├── BackendApplication.java       # Main Spring Boot entry point (configures Asia/Manila timezone)
        │   │   ├── config/
        │   │   │   └── WebConfig.java            # CORS settings and static `/uploads/**` image serving
        │   │   ├── controller/
        │   │   │   └── LostLinkController.java   # REST API endpoints (`/api/items`, `/api/reports`, `/api/photos`)
        │   │   ├── dto/
        │   │   │   └── ItemRequest.java          # Request DTO with input validation and Asia/Manila date checking
        │   │   ├── enums/
        │   │   │   ├── ReportStatus.java         # Lifecycle statuses: OPEN, CLAIMED, RESOLVED
        │   │   │   └── ReportType.java           # Report types: LOST, FOUND
        │   │   ├── exception/
        │   │   │   ├── ForbiddenOperationException.java  # Custom exception mapped to HTTP 403 Forbidden
        │   │   │   ├── ResourceNotFoundException.java    # Custom exception mapped to HTTP 404 Not Found
        │   │   │   └── GlobalExceptionHandler.java       # Centralized JSON error responses
        │   │   ├── model/
        │   │   │   ├── Item.java                 # Abstract parent JPA entity mapped to MySQL `items` table
        │   │   │   ├── LostItem.java             # Concrete Lost report entity (`extends Item`)
        │   │   │   └── FoundItem.java            # Concrete Found report entity (`extends Item`)
        │   │   ├── repository/
        │   │   │   └── ItemRepository.java       # Spring Data JPA repository with custom keyword search query
        │   │   └── service/
        │   │       ├── ItemService.java          # Service interface defining report operations
        │   │       ├── LostAndFoundManager.java  # Business logic, status transition rules, and ownership verification
        │   │       ├── OwnerTokenService.java    # 256-bit random owner key generation and SHA-256 hashing
        │   │       └── PhotoStorageService.java  # Image validation (magic bytes, 5 MB limit) and file storage
        │   └── resources/
        │       ├── application.properties        # Server port, MySQL credentials, JPA config, and upload limits
        │       └── static/                       # Synced copies of `index.html`, `board.html`, `style.css`, `script.js`
        └── test/
            ├── java/campus_lostlink/
            │   └── BackendApplicationTests.java  # Automated JUnit 5 tests for status transitions, counters, and ownership
            └── resources/
                └── application.properties        # Isolated test database configuration for `mvnw test`
```

<h3>Key File Responsibilities</h3>

<ul>
  <li><code>index.html</code> — Landing page layout showcasing Campus LostLink, live report counters, and the 3 most recent active reports.</li>
  <li><code>board.html</code> — Main Campus Noticeboard with live report counters, four browsing tabs (<em>All items, Lost, Found, Returned / Claimed</em>), search/category controls, the report submission/editing modal, the report details modal, and the full-size image lightbox.</li>
  <li><code>style.css</code> — Handles the green-and-cream visual palette, typography, cards, modals, lightbox viewer, and responsive layouts for desktop, tablet, and mobile screens.</li>
  <li><code>script.js</code> — Manages all interactive behavior, API requests (<code>fetch</code>), form validation, photo uploads, search/category filtering, report counters, lightbox viewing, and silent per-report ownership key handling.</li>
  <li><code>database/campus_lostlink.sql</code> — Initializes the <code>campus_lostlink</code> MySQL schema and <code>items</code> table.</li>
  <li><code>backend/</code> — Contains the complete Java Spring Boot REST API, OOP domain entities, business logic, ownership verification, and server-side photo storage.</li>
</ul>

<hr />

<h2 id="-how-to-run-the-program">🚀 How to Run the Program</h2>

<h3>1. Running Locally (Visual Studio Code + Backend)</h3>

<p><strong>Step A — Start the Database &amp; Spring Boot Backend (required for saving and loading reports):</strong></p>

<ol>
  <li>Make sure <strong>MySQL</strong> is running locally on port <code>3306</code> and execute <code>database/campus_lostlink.sql</code> if the <code>campus_lostlink</code> database does not exist yet.</li>
  <li>Verify your MySQL username and password in <code>backend/src/main/resources/application.properties</code>.</li>
  <li>Open a terminal inside the <code>backend</code> folder and run:
    <pre><code>.\mvnw.cmd spring-boot:run</code></pre>
    <em>(To run the automated tests first, use <code>.\mvnw.cmd test</code>.)</em>
  </li>
</ol>

<p><strong>Step B — Open the Website in Your Browser:</strong></p>

<ol>
  <li>Download or clone this repository from GitHub.</li>
  <li>Open the <code>Campus_LostLink</code> project folder in <strong>Visual Studio Code</strong>.</li>
  <li>Install the <strong>Live Server</strong> extension by Ritwick Dey (if you do not have it yet).</li>
  <li>Right-click <code>index.html</code> in the VS Code Explorer sidebar.</li>
  <li>Select <strong>"Open with Live Server"</strong>.</li>
  <li>The website will open automatically in your default browser and connect to the local backend on <code>http://localhost:8080</code>. <em>(You can also visit <code>http://localhost:8080/index.html</code> directly once Spring Boot is running.)</em></li>
</ol>

<h3>2. Render Deployment (Optional)</h3>

<p>
  <strong>Render</strong> is a cloud hosting platform that allows a web application to be accessed through a public online URL—so users can open the website directly in their browser without downloading the source code or running VS Code Live Server on their computers.
</p>

<ul>
  <li><strong>Frontend / Static Site Hosting:</strong> When a repository is connected to Render as a Static Site, Render publishes the HTML, CSS, and JavaScript files and generates an accessible public URL for browsing the interface.</li>
  <li><strong>Full-Stack Hosting with the Included Dockerfile:</strong> Because Campus LostLink saves reports and photos through its Java Spring Boot backend and MySQL database, the repository includes a <code>Dockerfile</code> so it can also be deployed on Render as a <strong>Web Service</strong> connected to a cloud MySQL database via environment variables (<code>DB_URL</code>, <code>DB_USERNAME</code>, <code>DB_PASSWORD</code>).</li>
</ul>

<p>
  <em>Note: Deploying to Render is an optional step for online sharing and is not required to run or test Campus LostLink locally.</em>
</p>

<hr />

<h2 id="-team-members">👥 Team Members</h2>

<div align="center">
  <table width="100%">
    <thead>
      <tr>
        <th align="left" width="35%">Member</th>
        <th align="left" width="45%">Role</th>
        <th align="left" width="20%">GitHub</th>
      </tr>
    </thead>

    <tbody>
      <tr>
        <td>
          <strong>Arishcia Mae S. Ellamil</strong>
        </td>
        <td>
          <em>Frontend Developer / JavaScript Developer</em>
        </td>
        <td>
          <a href="https://github.com/aleina55">@aleina55</a>
        </td>
      </tr>

      <tr>
        <td>
          <strong>Jermaine Encinares</strong>
        </td>
        <td>
          <em>Project Lead / Backend Developer</em>
        </td>
        <td>
          <a href="https://github.com/25-00907-jermaine">@25-00907-jermaine</a>
        </td>
      </tr>

      <tr>
        <td>
          <strong>Jethro Isidore R. Vereña</strong>
        </td>
        <td>
          <em>HTML Developer / UI Developer</em>
        </td>
        <td>
          <a href="https://github.com/jetro18">@jethro18</a>
        </td>
      </tr>
    </tbody>
  </table>
</div>

<hr />

<h2 id="-acknowledgment">🙏 Acknowledgment</h2>

<p>
  We would like to express our sincere gratitude to our instructor, <strong>Ms. Fatima Marie P. Agdon</strong>, for her guidance, clear instructions, and continuous support throughout the development of Campus LostLink in <strong>OOP 101</strong>. Her lessons helped us understand how to organize and apply Object-Oriented Programming principles in a real, working application.
</p>

<p>
  We also extend our heartfelt appreciation to our classmates, friends, and everyone who tested features, shared suggestions, and supported our team in bringing Campus LostLink to completion.
</p>

<hr />

<div align="center">

<h2>💚 Thank you for visiting Campus LostLink!</h2>

<p><strong><em>"Lost happens. Found starts here."</em></strong></p>

<p>
  Thank you to everyone who took the time to explore our project, review our code, and support student-built solutions for a more connected campus community.
</p>

</div>
