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
  <li>📢 <strong>Report a Lost Item</strong> — Post details about a misplaced item directly to the campus noticeboard.</li>
  <li>🙌 <strong>Report a Found Item</strong> — List an item found around campus so its rightful owner can identify and recover it.</li>
  <li>📝 <strong>Add Complete Item Information</strong> — Include the item name, category (<em>Personal items, Electronics, School essentials, Clothing, Other</em>), location, date lost/found (validated against <code>Asia/Manila</code> time so future dates are rejected), description, and handover/contact instructions.</li>
  <li>👤 <strong>See Who Posted Each Report</strong> — Every report requires the reporter's name in the <strong>Your name</strong> field and clearly displays <code>Posted by: [Name]</code> on report cards and in the report details modal.</li>
  <li>📸 <strong>Upload and Inspect Item Photos</strong> — Attach an optional JPG, PNG, or WebP photo (up to 5 MB) stored on the server, and click any uploaded image on a card or in report details to open a <strong>full-size image viewer (lightbox)</strong> without cropping.</li>
  <li>📊 <strong>View Live Report Counters</strong> — See real-time <strong>Total Reports</strong>, <strong>Lost Reports</strong>, and <strong>Found Reports</strong> statistics calculated directly from the database on both the homepage and the noticeboard.</li>
  <li>🗂️ <strong>Browse Four Organized Sections</strong> — Switch cleanly between <strong>All items</strong> (active Lost and Found reports), <strong>Lost</strong> (active Lost only), <strong>Found</strong> (active Found only), and <strong>Returned / Claimed</strong> (completed reports).</li>
  <li>🔎 <strong>Search, Filter, and Sort Reports</strong> — Search within the selected section by item name, location, description, category, or reporter's name, filter by category, and sort by newest or oldest.</li>
  <li>🔗 <strong>View Possible Connections</strong> — Automatically see suggested opposite-type open reports in the same category when viewing an active report's details.</li>
  <li>✅ <strong>Mark a Lost Item as Returned</strong> — Report owners can mark their active Lost report as <strong>Returned</strong> (moving it to <em>Returned / Claimed</em>).</li>
  <li>🏷️ <strong>Mark a Found Item as Claimed</strong> — Report owners can mark their active Found report as <strong>Claimed</strong> (moving it to <em>Returned / Claimed</em>).</li>
  <li>🔄 <strong>Reopen, Edit, or Delete Own Reports</strong> — Report owners can reopen completed reports back to active listings, edit details/photos, or delete their own reports. Management actions are automatically restricted to the original submitting browser using silent per-report SHA-256 ownership keys verified by the backend.</li>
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
      <td><strong>🔒 Encapsulation</strong></td>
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
      <td><strong>🎭 Abstraction</strong></td>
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
      <td><strong>🧬 Inheritance</strong></td>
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
      <td><strong>🔄 Polymorphism</strong></td>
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
<style>
  @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&amp;display=swap');
  @import url('https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;500&amp;display=swap');
  text { font-family: 'Inter', system-ui, sans-serif; }
  .mono { font-family: 'JetBrains Mono', 'SF Mono', 'Fira Code', ui-monospace, monospace; }
  svg {
    /* Derived from --bg and --fg (overridable via --line, --accent, etc.) */
    --_text:          var(--fg);
    --_text-sec:      var(--muted, color-mix(in srgb, var(--fg) 60%, var(--bg)));
    --_text-muted:    var(--muted, color-mix(in srgb, var(--fg) 40%, var(--bg)));
    --_text-faint:    color-mix(in srgb, var(--fg) 25%, var(--bg));
    --_line:          var(--line, color-mix(in srgb, var(--fg) 50%, var(--bg)));
    --_arrow:         var(--accent, color-mix(in srgb, var(--fg) 85%, var(--bg)));
    --_node-fill:     var(--surface, color-mix(in srgb, var(--fg) 3%, var(--bg)));
    --_node-stroke:   var(--border, color-mix(in srgb, var(--fg) 20%, var(--bg)));
    --_group-fill:    var(--bg);
    --_group-hdr:     color-mix(in srgb, var(--fg) 5%, var(--bg));
    --_inner-stroke:  color-mix(in srgb, var(--fg) 12%, var(--bg));
    --_key-badge:     color-mix(in srgb, var(--fg) 10%, var(--bg));
  }
</style>
<defs>
  <marker id="cls-inherit" markerWidth="12" markerHeight="10" refX="12" refY="5" orient="auto-start-reverse">
    <polygon points="0 0, 12 5, 0 10" fill="var(--bg)" stroke="var(--_arrow)" stroke-width="1.5" />
  </marker>
  <marker id="cls-composition" markerWidth="12" markerHeight="10" refX="0" refY="5" orient="auto-start-reverse">
    <polygon points="6 0, 12 5, 6 10, 0 5" fill="var(--_arrow)" stroke="var(--_arrow)" stroke-width="1" />
  </marker>
  <marker id="cls-aggregation" markerWidth="12" markerHeight="10" refX="0" refY="5" orient="auto-start-reverse">
    <polygon points="6 0, 12 5, 6 10, 0 5" fill="var(--bg)" stroke="var(--_arrow)" stroke-width="1.5" />
  </marker>
  <marker id="cls-arrow" markerWidth="8" markerHeight="6" refX="8" refY="3" orient="auto-start-reverse">
    <polyline points="0 0, 8 3, 0 6" fill="none" stroke="var(--_arrow)" stroke-width="1.5" />
  </marker>
</defs>
<polyline class="class-relationship" data-from="Item" data-to="LostItem" data-type="inheritance" data-marker-at="from" data-label="extends" points="1081.478,2213.2 1081.478,2223.2 2102.744666666667,2223.2 2102.744666666667,2372.1666666666665" fill="none" stroke="var(--_line)" stroke-width="1" marker-start="url(#cls-inherit)" />
<polyline class="class-relationship" data-from="Item" data-to="FoundItem" data-type="inheritance" data-marker-at="from" data-label="extends" points="948.0780000000002,2213.2 948.0780000000002,2223.2 949.3600000000001,2223.2 949.3600000000001,2372.1666666666665" fill="none" stroke="var(--_line)" stroke-width="1" marker-start="url(#cls-inherit)" />
<polyline class="class-relationship" data-from="ItemService" data-to="LostAndFoundManager" data-type="realization" data-marker-at="from" data-label="implements" points="1509.678,772.3 1509.678,912.5999999999999" fill="none" stroke="var(--_line)" stroke-width="1" stroke-dasharray="6 4" marker-start="url(#cls-inherit)" />
<polyline class="class-relationship" data-from="LostLinkController" data-to="ItemService" data-type="association" data-marker-at="to" data-label="uses" data-from-cardinality="1" data-to-cardinality="1" points="1998.5351428571432,388 1998.535142857143,408 1509.6780000000003,408 1509.678,528.3" fill="none" stroke="var(--_line)" stroke-width="1" marker-end="url(#cls-arrow)" />
<polyline class="class-relationship" data-from="LostLinkController" data-to="PhotoStorageService" data-type="association" data-marker-at="to" data-label="uses" data-from-cardinality="1" data-to-cardinality="1" points="2081.9065714285716,388 2081.9065714285716,398 2024.544666666667,398 2024.544666666667,1400.8999999999999" fill="none" stroke="var(--_line)" stroke-width="1" marker-end="url(#cls-arrow)" />
<polyline class="class-relationship" data-from="LostAndFoundManager" data-to="ItemRepository" data-type="association" data-marker-at="to" data-label="uses" data-from-cardinality="1" data-to-cardinality="1" points="1436.728,1260.6 1436.7280000000003,1300.6 1014.7780000000002,1300.6 1014.7780000000002,1462.8999999999999" fill="none" stroke="var(--_line)" stroke-width="1" marker-end="url(#cls-arrow)" />
<polyline class="class-relationship" data-from="LostAndFoundManager" data-to="PhotoStorageService" data-type="association" data-marker-at="to" data-label="uses" data-from-cardinality="1" data-to-cardinality="1" points="1655.5780000000002,1260.6 1655.5780000000002,1280.6 1893.8113333333336,1280.6 1893.8113333333336,1400.8999999999999" fill="none" stroke="var(--_line)" stroke-width="1" marker-end="url(#cls-arrow)" />
<polyline class="class-relationship" data-from="LostAndFoundManager" data-to="OwnerTokenService" data-type="association" data-marker-at="to" data-label="uses" data-from-cardinality="1" data-to-cardinality="1" points="1509.678,1260.6 1509.6780000000003,1400.8999999999999" fill="none" stroke="var(--_line)" stroke-width="1" marker-end="url(#cls-arrow)" />
<polyline class="class-relationship" data-from="LostLinkController" data-to="ItemRequest" data-type="dependency" data-marker-at="to" data-label="validates" points="2248.649428571429,388 2248.649428571429,408 2318.9446666666668,408 2318.9446666666668,1400.8999999999999" fill="none" stroke="var(--_line)" stroke-width="1" stroke-dasharray="6 4" marker-end="url(#cls-arrow)" />
<polyline class="class-relationship" data-from="LostLinkController" data-to="LostItem" data-type="dependency" data-marker-at="to" data-label="creates" points="2165.2780000000002,388 2165.2780000000002,2372.1666666666665" fill="none" stroke="var(--_line)" stroke-width="1" stroke-dasharray="6 4" marker-end="url(#cls-arrow)" />
<polyline class="class-relationship" data-from="LostLinkController" data-to="FoundItem" data-type="dependency" data-marker-at="to" data-label="creates" points="1915.1637142857146,388 1915.1637142857144,398 88.47800000000007,398 88.47800000000007,2303.5 886.8266666666668,2303.5 886.8266666666668,2372.1666666666665" fill="none" stroke="var(--_line)" stroke-width="1" stroke-dasharray="6 4" marker-end="url(#cls-arrow)" />
<polyline class="class-relationship" data-from="LostLinkController" data-to="ReportType" data-type="dependency" data-marker-at="to" data-label="parses" points="2332.0208571428575,388 2332.0208571428575,398 2430.2780000000002,398 2430.2780000000002,2637.8" fill="none" stroke="var(--_line)" stroke-width="1" stroke-dasharray="6 4" marker-end="url(#cls-arrow)" />
<polyline class="class-relationship" data-from="ItemRepository" data-to="Item" data-type="dependency" data-marker-at="to" data-label="persists" points="1014.7780000000002,1626.8999999999999 1014.7780000000001,1829.1999999999998" fill="none" stroke="var(--_line)" stroke-width="1" stroke-dasharray="6 4" marker-end="url(#cls-arrow)" />
<polyline class="class-relationship" data-from="Item" data-to="ReportStatus" data-type="dependency" data-marker-at="to" data-label="validates" points="1014.7780000000001,2213.2 1014.7780000000002,2303.5 1654.3446666666669,2303.5 1654.344666666667,2353.5" fill="none" stroke="var(--_line)" stroke-width="1" stroke-dasharray="6 4" marker-end="url(#cls-arrow)" />
<polyline class="class-relationship" data-from="LostItem" data-to="ReportType" data-type="dependency" data-marker-at="to" data-label="uses" points="2134.011333333334,2460.1666666666665 2134.0113333333334,2587.8 2360.2780000000002,2587.8 2360.2780000000002,2637.8" fill="none" stroke="var(--_line)" stroke-width="1" stroke-dasharray="6 4" marker-end="url(#cls-arrow)" />
<polyline class="class-relationship" data-from="FoundItem" data-to="ReportType" data-type="dependency" data-marker-at="to" data-label="uses" points="918.0933333333335,2460.1666666666665 918.0933333333337,2597.8 2290.2780000000002,2597.8 2290.2780000000002,2637.8" fill="none" stroke="var(--_line)" stroke-width="1" stroke-dasharray="6 4" marker-end="url(#cls-arrow)" />
<polyline class="class-relationship" data-from="LostAndFoundManager" data-to="ReportStatus" data-type="dependency" data-marker-at="to" data-label="validates transitions" points="1582.6280000000002,1260.6 1582.6280000000002,1290.6 1752.0780000000004,1290.6 1752.0780000000004,2353.5" fill="none" stroke="var(--_line)" stroke-width="1" stroke-dasharray="6 4" marker-end="url(#cls-arrow)" />
<polyline class="class-relationship" data-from="LostAndFoundManager" data-to="ItemRequest" data-type="dependency" data-marker-at="to" data-label="reads" points="1728.5280000000002,1260.6 1728.5280000000002,1270.6 2247.6113333333337,1270.6 2247.6113333333337,1400.8999999999999" fill="none" stroke="var(--_line)" stroke-width="1" stroke-dasharray="6 4" marker-end="url(#cls-arrow)" />
<polyline class="class-relationship" data-from="LostAndFoundManager" data-to="ResourceNotFoundException" data-type="dependency" data-marker-at="to" data-label="throws" points="1363.7780000000002,1260.6 1363.7780000000002,1290.6 652.3446666666671,1290.6 652.344666666667,1400.8999999999999" fill="none" stroke="var(--_line)" stroke-width="1" stroke-dasharray="6 4" marker-end="url(#cls-arrow)" />
<polyline class="class-relationship" data-from="LostAndFoundManager" data-to="ForbiddenOperationException" data-type="dependency" data-marker-at="to" data-label="throws" points="1290.8280000000002,1260.6 1290.8280000000004,1280.6 308.1446666666668,1280.6 308.1446666666667,1400.8999999999999" fill="none" stroke="var(--_line)" stroke-width="1" stroke-dasharray="6 4" marker-end="url(#cls-arrow)" />
<polyline class="class-relationship" data-from="GlobalExceptionHandler" data-to="ResourceNotFoundException" data-type="dependency" data-marker-at="to" data-label="handles 404" points="552.4113333333337,1260.6 552.4113333333337,1400.8999999999999" fill="none" stroke="var(--_line)" stroke-width="1" stroke-dasharray="6 4" marker-end="url(#cls-arrow)" />
<polyline class="class-relationship" data-from="GlobalExceptionHandler" data-to="ForbiddenOperationException" data-type="dependency" data-marker-at="to" data-label="handles 403" points="379.8780000000004,1260.6 379.8780000000004,1270.6 203.81133333333355,1270.6 203.81133333333338,1400.8999999999999" fill="none" stroke="var(--_line)" stroke-width="1" stroke-dasharray="6 4" marker-end="url(#cls-arrow)" />
<g class="class-node" data-id="LostLinkController" data-label="LostLinkController">
  <rect x="1831.792285714286" y="40" width="583.6" height="348" rx="0" ry="0" fill="var(--_node-fill)" stroke="var(--_node-stroke)" stroke-width="1" />
  <rect x="1831.792285714286" y="40" width="583.6" height="32" rx="0" ry="0" fill="var(--_group-hdr)" stroke="var(--_node-stroke)" stroke-width="1" />
  <text x="2123.592285714286" y="56" text-anchor="middle" font-size="13" font-weight="700" fill="var(--_text)" dy="4.55">LostLinkController</text>
  <line x1="1831.792285714286" y1="72" x2="2415.392285714286" y2="72" stroke="var(--_node-stroke)" stroke-width="0.75" />
  <text x="1839.792285714286" y="86" class="mono" dy="0.35em" font-size="11" font-weight="400" text-decoration="underline"><tspan fill="var(--_text-faint)">+ </tspan><tspan fill="var(--_text-sec)">OWNER_TOKEN_HEADER</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">String</tspan></text>
  <text x="1839.792285714286" y="106" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">- </tspan><tspan fill="var(--_text-sec)">itemService</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">ItemService</tspan></text>
  <text x="1839.792285714286" y="126" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">- </tspan><tspan fill="var(--_text-sec)">photoStorageService</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">PhotoStorageService</tspan></text>
  <line x1="1831.792285714286" y1="140" x2="2415.392285714286" y2="140" stroke="var(--_node-stroke)" stroke-width="0.75" />
  <text x="1839.792285714286" y="154" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">+ </tspan><tspan fill="var(--_text-sec)">checkServer()</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">Map~String, String~</tspan></text>
  <text x="1839.792285714286" y="174" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">+ </tspan><tspan fill="var(--_text-sec)">getAllItems(String type, String category, String status, String keyword)</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">List~Item~</tspan></text>
  <text x="1839.792285714286" y="194" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">+ </tspan><tspan fill="var(--_text-sec)">getItemById(Long itemId)</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">Item</tspan></text>
  <text x="1839.792285714286" y="214" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">+ </tspan><tspan fill="var(--_text-sec)">searchItems(String name, String keyword)</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">List~Item~</tspan></text>
  <text x="1839.792285714286" y="234" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">+ </tspan><tspan fill="var(--_text-sec)">reportLostItem(ItemRequest request)</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">Item</tspan></text>
  <text x="1839.792285714286" y="254" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">+ </tspan><tspan fill="var(--_text-sec)">reportFoundItem(ItemRequest request)</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">Item</tspan></text>
  <text x="1839.792285714286" y="274" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">+ </tspan><tspan fill="var(--_text-sec)">createReportJson(ItemRequest request)</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">Item</tspan></text>
  <text x="1839.792285714286" y="294" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">+ </tspan><tspan fill="var(--_text-sec)">updateItem(Long itemId, ItemRequest request, String ownerToken)</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">Item</tspan></text>
  <text x="1839.792285714286" y="314" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">+ </tspan><tspan fill="var(--_text-sec)">updateItemStatus(Long itemId, String status, Map body, String ownerToken)</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">Item</tspan></text>
  <text x="1839.792285714286" y="334" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">+ </tspan><tspan fill="var(--_text-sec)">deleteItem(Long itemId, String ownerToken)</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">void</tspan></text>
  <text x="1839.792285714286" y="354" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">+ </tspan><tspan fill="var(--_text-sec)">verifyReportOwner(Long itemId, String ownerToken)</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">Map~String, Object~</tspan></text>
  <text x="1839.792285714286" y="374" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">+ </tspan><tspan fill="var(--_text-sec)">uploadPhoto(MultipartFile file)</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">Map~String, String~</tspan></text>
</g>
<g class="class-node" data-id="ItemRequest" data-label="ItemRequest">
  <rect x="2176.2780000000002" y="1400.8999999999999" width="214" height="288" rx="0" ry="0" fill="var(--_node-fill)" stroke="var(--_node-stroke)" stroke-width="1" />
  <rect x="2176.2780000000002" y="1400.8999999999999" width="214" height="32" rx="0" ry="0" fill="var(--_group-hdr)" stroke="var(--_node-stroke)" stroke-width="1" />
  <text x="2283.2780000000002" y="1416.8999999999999" text-anchor="middle" font-size="13" font-weight="700" fill="var(--_text)" dy="4.55">ItemRequest</text>
  <line x1="2176.2780000000002" y1="1432.8999999999999" x2="2390.2780000000002" y2="1432.8999999999999" stroke="var(--_node-stroke)" stroke-width="0.75" />
  <text x="2184.2780000000002" y="1446.8999999999999" class="mono" dy="0.35em" font-size="11" font-weight="400" text-decoration="underline"><tspan fill="var(--_text-faint)">+ </tspan><tspan fill="var(--_text-sec)">MANILA_ZONE</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">ZoneId</tspan></text>
  <text x="2184.2780000000002" y="1466.8999999999999" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">- </tspan><tspan fill="var(--_text-sec)">type</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">String</tspan></text>
  <text x="2184.2780000000002" y="1486.8999999999999" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">- </tspan><tspan fill="var(--_text-sec)">itemName</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">String</tspan></text>
  <text x="2184.2780000000002" y="1506.8999999999999" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">- </tspan><tspan fill="var(--_text-sec)">category</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">String</tspan></text>
  <text x="2184.2780000000002" y="1526.8999999999999" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">- </tspan><tspan fill="var(--_text-sec)">description</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">String</tspan></text>
  <text x="2184.2780000000002" y="1546.8999999999999" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">- </tspan><tspan fill="var(--_text-sec)">location</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">String</tspan></text>
  <text x="2184.2780000000002" y="1566.8999999999999" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">- </tspan><tspan fill="var(--_text-sec)">dateReported</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">LocalDate</tspan></text>
  <text x="2184.2780000000002" y="1586.8999999999999" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">- </tspan><tspan fill="var(--_text-sec)">status</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">String</tspan></text>
  <text x="2184.2780000000002" y="1606.8999999999999" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">- </tspan><tspan fill="var(--_text-sec)">imagePath</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">String</tspan></text>
  <text x="2184.2780000000002" y="1626.8999999999999" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">- </tspan><tspan fill="var(--_text-sec)">contact</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">String</tspan></text>
  <text x="2184.2780000000002" y="1646.8999999999999" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">- </tspan><tspan fill="var(--_text-sec)">postedBy</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">String</tspan></text>
  <line x1="2176.2780000000002" y1="1660.8999999999999" x2="2390.2780000000002" y2="1660.8999999999999" stroke="var(--_node-stroke)" stroke-width="0.75" />
  <text x="2184.2780000000002" y="1674.8999999999999" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">+ </tspan><tspan fill="var(--_text-sec)">isDateNotInFuture()</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">boolean</tspan></text>
</g>
<g class="class-node" data-id="ItemService" data-label="ItemService" data-annotation="interface">
  <rect x="1217.8780000000002" y="528.3" width="583.6" height="244" rx="0" ry="0" fill="var(--_node-fill)" stroke="var(--_node-stroke)" stroke-width="1" />
  <rect x="1217.8780000000002" y="528.3" width="583.6" height="48" rx="0" ry="0" fill="var(--_group-hdr)" stroke="var(--_node-stroke)" stroke-width="1" />
  <text x="1509.678" y="540.3" text-anchor="middle" dy="0.35em" font-size="10" font-weight="500" font-style="italic" fill="var(--_text-muted)">&lt;&lt;interface&gt;&gt;</text>
  <text x="1509.678" y="558.3" text-anchor="middle" font-size="13" font-weight="700" fill="var(--_text)" dy="4.55">ItemService</text>
  <line x1="1217.8780000000002" y1="576.3" x2="1801.478" y2="576.3" stroke="var(--_node-stroke)" stroke-width="0.75" />
  <line x1="1217.8780000000002" y1="584.3" x2="1801.478" y2="584.3" stroke="var(--_node-stroke)" stroke-width="0.75" />
  <text x="1225.8780000000002" y="598.3" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">+ </tspan><tspan fill="var(--_text-sec)">addItem(Item item)</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">Item</tspan></text>
  <text x="1225.8780000000002" y="618.3" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">+ </tspan><tspan fill="var(--_text-sec)">viewItems()</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">List~Item~</tspan></text>
  <text x="1225.8780000000002" y="638.3" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">+ </tspan><tspan fill="var(--_text-sec)">getItemById(Long itemId)</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">Item</tspan></text>
  <text x="1225.8780000000002" y="658.3" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">+ </tspan><tspan fill="var(--_text-sec)">searchItems(String keyword)</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">List~Item~</tspan></text>
  <text x="1225.8780000000002" y="678.3" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">+ </tspan><tspan fill="var(--_text-sec)">searchItems(String type, String category, String status, String keyword)</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">List~Item~</tspan></text>
  <text x="1225.8780000000002" y="698.3" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">+ </tspan><tspan fill="var(--_text-sec)">updateStatus(Long itemId, String newStatus, String suppliedOwnerKey)</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">Item</tspan></text>
  <text x="1225.8780000000002" y="718.3" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">+ </tspan><tspan fill="var(--_text-sec)">updateItem(Long itemId, ItemRequest request, String suppliedOwnerKey)</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">Item</tspan></text>
  <text x="1225.8780000000002" y="738.3" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">+ </tspan><tspan fill="var(--_text-sec)">deleteItem(Long itemId, String suppliedOwnerKey)</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">void</tspan></text>
  <text x="1225.8780000000002" y="758.3" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">+ </tspan><tspan fill="var(--_text-sec)">verifyOwnership(Long itemId, String suppliedOwnerKey)</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">boolean</tspan></text>
</g>
<g class="class-node" data-id="LostAndFoundManager" data-label="LostAndFoundManager">
  <rect x="1217.8780000000002" y="912.5999999999999" width="583.6" height="348" rx="0" ry="0" fill="var(--_node-fill)" stroke="var(--_node-stroke)" stroke-width="1" />
  <rect x="1217.8780000000002" y="912.5999999999999" width="583.6" height="32" rx="0" ry="0" fill="var(--_group-hdr)" stroke="var(--_node-stroke)" stroke-width="1" />
  <text x="1509.678" y="928.5999999999999" text-anchor="middle" font-size="13" font-weight="700" fill="var(--_text)" dy="4.55">LostAndFoundManager</text>
  <line x1="1217.8780000000002" y1="944.5999999999999" x2="1801.478" y2="944.5999999999999" stroke="var(--_node-stroke)" stroke-width="0.75" />
  <text x="1225.8780000000002" y="958.5999999999999" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">- </tspan><tspan fill="var(--_text-sec)">itemRepository</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">ItemRepository</tspan></text>
  <text x="1225.8780000000002" y="978.5999999999999" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">- </tspan><tspan fill="var(--_text-sec)">photoStorageService</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">PhotoStorageService</tspan></text>
  <text x="1225.8780000000002" y="998.5999999999999" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">- </tspan><tspan fill="var(--_text-sec)">ownerTokenService</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">OwnerTokenService</tspan></text>
  <line x1="1217.8780000000002" y1="1012.5999999999999" x2="1801.478" y2="1012.5999999999999" stroke="var(--_node-stroke)" stroke-width="0.75" />
  <text x="1225.8780000000002" y="1026.6" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">+ </tspan><tspan fill="var(--_text-sec)">addItem(Item item)</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">Item</tspan></text>
  <text x="1225.8780000000002" y="1046.6" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">+ </tspan><tspan fill="var(--_text-sec)">viewItems()</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">List~Item~</tspan></text>
  <text x="1225.8780000000002" y="1066.6" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">+ </tspan><tspan fill="var(--_text-sec)">getItemById(Long itemId)</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">Item</tspan></text>
  <text x="1225.8780000000002" y="1086.6" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">+ </tspan><tspan fill="var(--_text-sec)">searchItems(String keyword)</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">List~Item~</tspan></text>
  <text x="1225.8780000000002" y="1106.6" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">+ </tspan><tspan fill="var(--_text-sec)">searchItems(String type, String category, String status, String keyword)</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">List~Item~</tspan></text>
  <text x="1225.8780000000002" y="1126.6" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">+ </tspan><tspan fill="var(--_text-sec)">updateStatus(Long itemId, String newStatus, String suppliedOwnerKey)</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">Item</tspan></text>
  <text x="1225.8780000000002" y="1146.6" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">+ </tspan><tspan fill="var(--_text-sec)">updateItem(Long itemId, ItemRequest request, String suppliedOwnerKey)</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">Item</tspan></text>
  <text x="1225.8780000000002" y="1166.6" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">+ </tspan><tspan fill="var(--_text-sec)">deleteItem(Long itemId, String suppliedOwnerKey)</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">void</tspan></text>
  <text x="1225.8780000000002" y="1186.6" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">+ </tspan><tspan fill="var(--_text-sec)">verifyOwnership(Long itemId, String suppliedOwnerKey)</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">boolean</tspan></text>
  <text x="1225.8780000000002" y="1206.6" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">- </tspan><tspan fill="var(--_text-sec)">verifyReportOwnership(Item item, String suppliedOwnerKey, String actionVerb)</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">void</tspan></text>
  <text x="1225.8780000000002" y="1226.6" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">- </tspan><tspan fill="var(--_text-sec)">validateStatusForReportType(Item item, ReportStatus targetStatus)</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">void</tspan></text>
  <text x="1225.8780000000002" y="1246.6" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">- </tspan><tspan fill="var(--_text-sec)">validateStatusTransition(Item item, ReportStatus targetStatus)</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">void</tspan></text>
</g>
<g class="class-node" data-id="OwnerTokenService" data-label="OwnerTokenService">
  <rect x="1277.2780000000002" y="1400.8999999999999" width="464.8" height="148" rx="0" ry="0" fill="var(--_node-fill)" stroke="var(--_node-stroke)" stroke-width="1" />
  <rect x="1277.2780000000002" y="1400.8999999999999" width="464.8" height="32" rx="0" ry="0" fill="var(--_group-hdr)" stroke="var(--_node-stroke)" stroke-width="1" />
  <text x="1509.6780000000003" y="1416.8999999999999" text-anchor="middle" font-size="13" font-weight="700" fill="var(--_text)" dy="4.55">OwnerTokenService</text>
  <line x1="1277.2780000000002" y1="1432.8999999999999" x2="1742.0780000000002" y2="1432.8999999999999" stroke="var(--_node-stroke)" stroke-width="0.75" />
  <text x="1285.2780000000002" y="1446.8999999999999" class="mono" dy="0.35em" font-size="11" font-weight="400" text-decoration="underline"><tspan fill="var(--_text-faint)">- </tspan><tspan fill="var(--_text-sec)">TOKEN_BYTE_LENGTH</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">int</tspan></text>
  <text x="1285.2780000000002" y="1466.8999999999999" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">- </tspan><tspan fill="var(--_text-sec)">secureRandom</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">SecureRandom</tspan></text>
  <line x1="1277.2780000000002" y1="1480.8999999999999" x2="1742.0780000000002" y2="1480.8999999999999" stroke="var(--_node-stroke)" stroke-width="0.75" />
  <text x="1285.2780000000002" y="1494.8999999999999" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">+ </tspan><tspan fill="var(--_text-sec)">generateOwnerKey()</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">String</tspan></text>
  <text x="1285.2780000000002" y="1514.8999999999999" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">+ </tspan><tspan fill="var(--_text-sec)">hashOwnerKey(String rawKey)</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">String</tspan></text>
  <text x="1285.2780000000002" y="1534.8999999999999" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">+ </tspan><tspan fill="var(--_text-sec)">verifyOwnerKey(String candidateRawKey, String storedHash)</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">boolean</tspan></text>
</g>
<g class="class-node" data-id="PhotoStorageService" data-label="PhotoStorageService">
  <rect x="1763.0780000000002" y="1400.8999999999999" width="392.2" height="188" rx="0" ry="0" fill="var(--_node-fill)" stroke="var(--_node-stroke)" stroke-width="1" />
  <rect x="1763.0780000000002" y="1400.8999999999999" width="392.2" height="32" rx="0" ry="0" fill="var(--_group-hdr)" stroke="var(--_node-stroke)" stroke-width="1" />
  <text x="1959.178" y="1416.8999999999999" text-anchor="middle" font-size="13" font-weight="700" fill="var(--_text)" dy="4.55">PhotoStorageService</text>
  <line x1="1763.0780000000002" y1="1432.8999999999999" x2="2155.2780000000002" y2="1432.8999999999999" stroke="var(--_node-stroke)" stroke-width="0.75" />
  <text x="1771.0780000000002" y="1446.8999999999999" class="mono" dy="0.35em" font-size="11" font-weight="400" text-decoration="underline"><tspan fill="var(--_text-faint)">- </tspan><tspan fill="var(--_text-sec)">MAX_FILE_SIZE</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">long</tspan></text>
  <text x="1771.0780000000002" y="1466.8999999999999" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">- </tspan><tspan fill="var(--_text-sec)">uploadDirectory</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">Path</tspan></text>
  <line x1="1763.0780000000002" y1="1480.8999999999999" x2="2155.2780000000002" y2="1480.8999999999999" stroke="var(--_node-stroke)" stroke-width="0.75" />
  <text x="1771.0780000000002" y="1494.8999999999999" class="mono" dy="0.35em" font-size="11" font-weight="400" text-decoration="underline"><tspan fill="var(--_text-faint)">+ </tspan><tspan fill="var(--_text-sec)">resolveUploadDirectory(String configuredDir)</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">$ Path</tspan></text>
  <text x="1771.0780000000002" y="1514.8999999999999" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">+ </tspan><tspan fill="var(--_text-sec)">getUploadDirectory()</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">Path</tspan></text>
  <text x="1771.0780000000002" y="1534.8999999999999" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">+ </tspan><tspan fill="var(--_text-sec)">store(MultipartFile file)</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">String</tspan></text>
  <text x="1771.0780000000002" y="1554.8999999999999" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">+ </tspan><tspan fill="var(--_text-sec)">deletePhotoIfPresent(String imagePath)</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">void</tspan></text>
  <text x="1771.0780000000002" y="1574.8999999999999" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">- </tspan><tspan fill="var(--_text-sec)">validateAndResolveExtension(MultipartFile file)</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">String</tspan></text>
</g>
<g class="class-node" data-id="ItemRepository" data-label="ItemRepository" data-annotation="interface">
  <rect x="792.2780000000002" y="1462.8999999999999" width="445" height="164" rx="0" ry="0" fill="var(--_node-fill)" stroke="var(--_node-stroke)" stroke-width="1" />
  <rect x="792.2780000000002" y="1462.8999999999999" width="445" height="48" rx="0" ry="0" fill="var(--_group-hdr)" stroke="var(--_node-stroke)" stroke-width="1" />
  <text x="1014.7780000000002" y="1474.8999999999999" text-anchor="middle" dy="0.35em" font-size="10" font-weight="500" font-style="italic" fill="var(--_text-muted)">&lt;&lt;interface&gt;&gt;</text>
  <text x="1014.7780000000002" y="1492.8999999999999" text-anchor="middle" font-size="13" font-weight="700" fill="var(--_text)" dy="4.55">ItemRepository</text>
  <line x1="792.2780000000002" y1="1510.8999999999999" x2="1237.2780000000002" y2="1510.8999999999999" stroke="var(--_node-stroke)" stroke-width="0.75" />
  <line x1="792.2780000000002" y1="1518.8999999999999" x2="1237.2780000000002" y2="1518.8999999999999" stroke="var(--_node-stroke)" stroke-width="0.75" />
  <text x="800.2780000000002" y="1532.8999999999999" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">+ </tspan><tspan fill="var(--_text-sec)">findByItemNameContainingIgnoreCase(String itemName)</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">List~Item~</tspan></text>
  <text x="800.2780000000002" y="1552.8999999999999" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">+ </tspan><tspan fill="var(--_text-sec)">findByCategoryIgnoreCase(String category)</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">List~Item~</tspan></text>
  <text x="800.2780000000002" y="1572.8999999999999" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">+ </tspan><tspan fill="var(--_text-sec)">findByStatusIgnoreCase(String status)</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">List~Item~</tspan></text>
  <text x="800.2780000000002" y="1592.8999999999999" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">+ </tspan><tspan fill="var(--_text-sec)">searchByKeyword(String keyword)</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">List~Item~</tspan></text>
  <text x="800.2780000000002" y="1612.8999999999999" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">+ </tspan><tspan fill="var(--_text-sec)">findAllByOrderByDateReportedDescItemIdDesc()</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">List~Item~</tspan></text>
</g>
<g class="class-node" data-id="Item" data-label="Item" data-annotation="abstract">
  <rect x="881.3780000000002" y="1829.1999999999998" width="266.79999999999995" height="384" rx="0" ry="0" fill="var(--_node-fill)" stroke="var(--_node-stroke)" stroke-width="1" />
  <rect x="881.3780000000002" y="1829.1999999999998" width="266.79999999999995" height="48" rx="0" ry="0" fill="var(--_group-hdr)" stroke="var(--_node-stroke)" stroke-width="1" />
  <text x="1014.7780000000001" y="1841.1999999999998" text-anchor="middle" dy="0.35em" font-size="10" font-weight="500" font-style="italic" fill="var(--_text-muted)">&lt;&lt;abstract&gt;&gt;</text>
  <text x="1014.7780000000001" y="1859.1999999999998" text-anchor="middle" font-size="13" font-weight="700" fill="var(--_text)" dy="4.55">Item</text>
  <line x1="881.3780000000002" y1="1877.1999999999998" x2="1148.178" y2="1877.1999999999998" stroke="var(--_node-stroke)" stroke-width="0.75" />
  <text x="889.3780000000002" y="1891.1999999999998" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">- </tspan><tspan fill="var(--_text-sec)">itemId</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">Long</tspan></text>
  <text x="889.3780000000002" y="1911.1999999999998" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">- </tspan><tspan fill="var(--_text-sec)">itemName</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">String</tspan></text>
  <text x="889.3780000000002" y="1931.1999999999998" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">- </tspan><tspan fill="var(--_text-sec)">category</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">String</tspan></text>
  <text x="889.3780000000002" y="1951.1999999999998" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">- </tspan><tspan fill="var(--_text-sec)">description</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">String</tspan></text>
  <text x="889.3780000000002" y="1971.1999999999998" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">- </tspan><tspan fill="var(--_text-sec)">location</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">String</tspan></text>
  <text x="889.3780000000002" y="1991.1999999999998" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">- </tspan><tspan fill="var(--_text-sec)">dateReported</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">LocalDate</tspan></text>
  <text x="889.3780000000002" y="2011.1999999999998" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">- </tspan><tspan fill="var(--_text-sec)">status</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">String</tspan></text>
  <text x="889.3780000000002" y="2031.1999999999998" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">- </tspan><tspan fill="var(--_text-sec)">imagePath</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">String</tspan></text>
  <text x="889.3780000000002" y="2051.2" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">- </tspan><tspan fill="var(--_text-sec)">contact</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">String</tspan></text>
  <text x="889.3780000000002" y="2071.2" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">- </tspan><tspan fill="var(--_text-sec)">postedBy</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">String</tspan></text>
  <text x="889.3780000000002" y="2091.2" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">- </tspan><tspan fill="var(--_text-sec)">ownerTokenHash</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">String</tspan></text>
  <text x="889.3780000000002" y="2111.2" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">- </tspan><tspan fill="var(--_text-sec)">ownerToken</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">String</tspan></text>
  <line x1="881.3780000000002" y1="2125.2" x2="1148.178" y2="2125.2" stroke="var(--_node-stroke)" stroke-width="0.75" />
  <text x="889.3780000000002" y="2139.2" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)"># </tspan><tspan fill="var(--_text-sec)">Item()</tspan></text>
  <text x="889.3780000000002" y="2159.2" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">+ </tspan><tspan fill="var(--_text-sec)">displayDetails()</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">String</tspan></text>
  <text x="889.3780000000002" y="2179.2" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">+ </tspan><tspan fill="var(--_text-sec)">updateStatus(String newStatus)</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">void</tspan></text>
  <text x="889.3780000000002" y="2199.2" class="mono" dy="0.35em" font-size="11" font-weight="400" font-style="italic"><tspan fill="var(--_text-faint)">+ </tspan><tspan fill="var(--_text-sec)">getType()</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">* String</tspan></text>
</g>
<g class="class-node" data-id="LostItem" data-label="LostItem">
  <rect x="2040.2113333333336" y="2372.1666666666665" width="187.6" height="88" rx="0" ry="0" fill="var(--_node-fill)" stroke="var(--_node-stroke)" stroke-width="1" />
  <rect x="2040.2113333333336" y="2372.1666666666665" width="187.6" height="32" rx="0" ry="0" fill="var(--_group-hdr)" stroke="var(--_node-stroke)" stroke-width="1" />
  <text x="2134.011333333334" y="2388.1666666666665" text-anchor="middle" font-size="13" font-weight="700" fill="var(--_text)" dy="4.55">LostItem</text>
  <line x1="2040.2113333333336" y1="2404.1666666666665" x2="2227.8113333333336" y2="2404.1666666666665" stroke="var(--_node-stroke)" stroke-width="0.75" />
  <line x1="2040.2113333333336" y1="2412.1666666666665" x2="2227.8113333333336" y2="2412.1666666666665" stroke="var(--_node-stroke)" stroke-width="0.75" />
  <text x="2048.2113333333336" y="2426.1666666666665" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">+ </tspan><tspan fill="var(--_text-sec)">displayDetails()</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">String</tspan></text>
  <text x="2048.2113333333336" y="2446.1666666666665" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">+ </tspan><tspan fill="var(--_text-sec)">getType()</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">String</tspan></text>
</g>
<g class="class-node" data-id="FoundItem" data-label="FoundItem">
  <rect x="824.2933333333335" y="2372.1666666666665" width="187.6" height="88" rx="0" ry="0" fill="var(--_node-fill)" stroke="var(--_node-stroke)" stroke-width="1" />
  <rect x="824.2933333333335" y="2372.1666666666665" width="187.6" height="32" rx="0" ry="0" fill="var(--_group-hdr)" stroke="var(--_node-stroke)" stroke-width="1" />
  <text x="918.0933333333335" y="2388.1666666666665" text-anchor="middle" font-size="13" font-weight="700" fill="var(--_text)" dy="4.55">FoundItem</text>
  <line x1="824.2933333333335" y1="2404.1666666666665" x2="1011.8933333333335" y2="2404.1666666666665" stroke="var(--_node-stroke)" stroke-width="0.75" />
  <line x1="824.2933333333335" y1="2412.1666666666665" x2="1011.8933333333335" y2="2412.1666666666665" stroke="var(--_node-stroke)" stroke-width="0.75" />
  <text x="832.2933333333335" y="2426.1666666666665" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">+ </tspan><tspan fill="var(--_text-sec)">displayDetails()</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">String</tspan></text>
  <text x="832.2933333333335" y="2446.1666666666665" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">+ </tspan><tspan fill="var(--_text-sec)">getType()</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">String</tspan></text>
</g>
<g class="class-node" data-id="ReportType" data-label="ReportType" data-annotation="enumeration">
  <rect x="2220.2780000000002" y="2637.8" width="280" height="164" rx="0" ry="0" fill="var(--_node-fill)" stroke="var(--_node-stroke)" stroke-width="1" />
  <rect x="2220.2780000000002" y="2637.8" width="280" height="48" rx="0" ry="0" fill="var(--_group-hdr)" stroke="var(--_node-stroke)" stroke-width="1" />
  <text x="2360.2780000000002" y="2649.8" text-anchor="middle" dy="0.35em" font-size="10" font-weight="500" font-style="italic" fill="var(--_text-muted)">&lt;&lt;enumeration&gt;&gt;</text>
  <text x="2360.2780000000002" y="2667.8" text-anchor="middle" font-size="13" font-weight="700" fill="var(--_text)" dy="4.55">ReportType</text>
  <line x1="2220.2780000000002" y1="2685.8" x2="2500.2780000000002" y2="2685.8" stroke="var(--_node-stroke)" stroke-width="0.75" />
  <text x="2228.2780000000002" y="2699.8" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-sec)">LOST</tspan></text>
  <text x="2228.2780000000002" y="2719.8" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-sec)">FOUND</tspan></text>
  <text x="2228.2780000000002" y="2739.8" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">- </tspan><tspan fill="var(--_text-sec)">displayName</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">String</tspan></text>
  <line x1="2220.2780000000002" y1="2753.8" x2="2500.2780000000002" y2="2753.8" stroke="var(--_node-stroke)" stroke-width="0.75" />
  <text x="2228.2780000000002" y="2767.8" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">+ </tspan><tspan fill="var(--_text-sec)">getDisplayName()</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">String</tspan></text>
  <text x="2228.2780000000002" y="2787.8" class="mono" dy="0.35em" font-size="11" font-weight="400" text-decoration="underline"><tspan fill="var(--_text-faint)">+ </tspan><tspan fill="var(--_text-sec)">fromString(String value)</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">$ ReportType</tspan></text>
</g>
<g class="class-node" data-id="ReportStatus" data-label="ReportStatus" data-annotation="enumeration">
  <rect x="1556.6113333333337" y="2353.5" width="293.2" height="144" rx="0" ry="0" fill="var(--_node-fill)" stroke="var(--_node-stroke)" stroke-width="1" />
  <rect x="1556.6113333333337" y="2353.5" width="293.2" height="48" rx="0" ry="0" fill="var(--_group-hdr)" stroke="var(--_node-stroke)" stroke-width="1" />
  <text x="1703.2113333333336" y="2365.5" text-anchor="middle" dy="0.35em" font-size="10" font-weight="500" font-style="italic" fill="var(--_text-muted)">&lt;&lt;enumeration&gt;&gt;</text>
  <text x="1703.2113333333336" y="2383.5" text-anchor="middle" font-size="13" font-weight="700" fill="var(--_text)" dy="4.55">ReportStatus</text>
  <line x1="1556.6113333333337" y1="2401.5" x2="1849.8113333333338" y2="2401.5" stroke="var(--_node-stroke)" stroke-width="0.75" />
  <text x="1564.6113333333337" y="2415.5" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-sec)">OPEN</tspan></text>
  <text x="1564.6113333333337" y="2435.5" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-sec)">CLAIMED</tspan></text>
  <text x="1564.6113333333337" y="2455.5" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-sec)">RESOLVED</tspan></text>
  <line x1="1556.6113333333337" y1="2469.5" x2="1849.8113333333338" y2="2469.5" stroke="var(--_node-stroke)" stroke-width="0.75" />
  <text x="1564.6113333333337" y="2483.5" class="mono" dy="0.35em" font-size="11" font-weight="400" text-decoration="underline"><tspan fill="var(--_text-faint)">+ </tspan><tspan fill="var(--_text-sec)">fromString(String value)</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">$ ReportStatus</tspan></text>
</g>
<g class="class-node" data-id="GlobalExceptionHandler" data-label="GlobalExceptionHandler">
  <rect x="207.34466666666708" y="1092.6" width="517.5999999999999" height="168" rx="0" ry="0" fill="var(--_node-fill)" stroke="var(--_node-stroke)" stroke-width="1" />
  <rect x="207.34466666666708" y="1092.6" width="517.5999999999999" height="32" rx="0" ry="0" fill="var(--_group-hdr)" stroke="var(--_node-stroke)" stroke-width="1" />
  <text x="466.14466666666704" y="1108.6" text-anchor="middle" font-size="13" font-weight="700" fill="var(--_text)" dy="4.55">GlobalExceptionHandler</text>
  <line x1="207.34466666666708" y1="1124.6" x2="724.944666666667" y2="1124.6" stroke="var(--_node-stroke)" stroke-width="0.75" />
  <line x1="207.34466666666708" y1="1132.6" x2="724.944666666667" y2="1132.6" stroke="var(--_node-stroke)" stroke-width="0.75" />
  <text x="215.34466666666708" y="1146.6" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">+ </tspan><tspan fill="var(--_text-sec)">handleNotFound(ResourceNotFoundException ex)</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">ResponseEntity</tspan></text>
  <text x="215.34466666666708" y="1166.6" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">+ </tspan><tspan fill="var(--_text-sec)">handleForbidden(ForbiddenOperationException ex)</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">ResponseEntity</tspan></text>
  <text x="215.34466666666708" y="1186.6" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">+ </tspan><tspan fill="var(--_text-sec)">handleValidationErrors(MethodArgumentNotValidException ex)</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">ResponseEntity</tspan></text>
  <text x="215.34466666666708" y="1206.6" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">+ </tspan><tspan fill="var(--_text-sec)">handleIllegalArgument(IllegalArgumentException ex)</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">ResponseEntity</tspan></text>
  <text x="215.34466666666708" y="1226.6" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">+ </tspan><tspan fill="var(--_text-sec)">handleMaxUploadSize(MaxUploadSizeExceededException ex)</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">ResponseEntity</tspan></text>
  <text x="215.34466666666708" y="1246.6" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">+ </tspan><tspan fill="var(--_text-sec)">handleGenericException(Exception ex)</tspan><tspan fill="var(--_text-faint)">: </tspan><tspan fill="var(--_text-muted)">ResponseEntity</tspan></text>
</g>
<g class="class-node" data-id="ResourceNotFoundException" data-label="ResourceNotFoundException">
  <rect x="452.4780000000003" y="1400.8999999999999" width="299.8" height="68" rx="0" ry="0" fill="var(--_node-fill)" stroke="var(--_node-stroke)" stroke-width="1" />
  <rect x="452.4780000000003" y="1400.8999999999999" width="299.8" height="32" rx="0" ry="0" fill="var(--_group-hdr)" stroke="var(--_node-stroke)" stroke-width="1" />
  <text x="602.3780000000003" y="1416.8999999999999" text-anchor="middle" font-size="13" font-weight="700" fill="var(--_text)" dy="4.55">ResourceNotFoundException</text>
  <line x1="452.4780000000003" y1="1432.8999999999999" x2="752.2780000000002" y2="1432.8999999999999" stroke="var(--_node-stroke)" stroke-width="0.75" />
  <line x1="452.4780000000003" y1="1440.8999999999999" x2="752.2780000000002" y2="1440.8999999999999" stroke="var(--_node-stroke)" stroke-width="0.75" />
  <text x="460.4780000000003" y="1454.8999999999999" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">+ </tspan><tspan fill="var(--_text-sec)">ResourceNotFoundException(String message)</tspan></text>
</g>
<g class="class-node" data-id="ForbiddenOperationException" data-label="ForbiddenOperationException">
  <rect x="99.47800000000007" y="1400.8999999999999" width="313" height="68" rx="0" ry="0" fill="var(--_node-fill)" stroke="var(--_node-stroke)" stroke-width="1" />
  <rect x="99.47800000000007" y="1400.8999999999999" width="313" height="32" rx="0" ry="0" fill="var(--_group-hdr)" stroke="var(--_node-stroke)" stroke-width="1" />
  <text x="255.97800000000007" y="1416.8999999999999" text-anchor="middle" font-size="13" font-weight="700" fill="var(--_text)" dy="4.55">ForbiddenOperationException</text>
  <line x1="99.47800000000007" y1="1432.8999999999999" x2="412.47800000000007" y2="1432.8999999999999" stroke="var(--_node-stroke)" stroke-width="0.75" />
  <line x1="99.47800000000007" y1="1440.8999999999999" x2="412.47800000000007" y2="1440.8999999999999" stroke="var(--_node-stroke)" stroke-width="0.75" />
  <text x="107.47800000000007" y="1454.8999999999999" class="mono" dy="0.35em" font-size="11" font-weight="400"><tspan fill="var(--_text-faint)">+ </tspan><tspan fill="var(--_text-sec)">ForbiddenOperationException(String message)</tspan></text>
</g>
<text x="2076.9116666666673" y="2275.35" font-size="11" text-anchor="middle" font-weight="400" fill="var(--_text-muted)" dy="3.8499999999999996">extends</text>
<text x="923.5270000000002" y="2275.35" font-size="11" text-anchor="middle" font-weight="400" fill="var(--_text-muted)" dy="3.8499999999999996">extends</text>
<text x="1477.3110000000004" y="834.4499999999999" font-size="11" text-anchor="middle" font-weight="400" fill="var(--_text-muted)" dy="3.8499999999999996">implements</text>
<text x="1490.9730000000002" y="450.15" font-size="11" text-anchor="middle" font-weight="400" fill="var(--_text-muted)" dy="3.8499999999999996">uses</text>
<text x="1984.5351428571432" y="402" font-size="11" text-anchor="middle" font-weight="400" fill="var(--_text-muted)" dy="3.8499999999999996">1</text>
<text x="1495.678" y="514.3" font-size="11" text-anchor="middle" font-weight="400" fill="var(--_text-muted)" dy="3.8499999999999996">1</text>
<text x="2005.839666666667" y="834.4499999999999" font-size="11" text-anchor="middle" font-weight="400" fill="var(--_text-muted)" dy="3.8499999999999996">uses</text>
<text x="2067.9065714285716" y="402" font-size="11" text-anchor="middle" font-weight="400" fill="var(--_text-muted)" dy="3.8499999999999996">1</text>
<text x="2010.544666666667" y="1386.8999999999999" font-size="11" text-anchor="middle" font-weight="400" fill="var(--_text-muted)" dy="3.8499999999999996">1</text>
<text x="996.0730000000002" y="1322.75" font-size="11" text-anchor="middle" font-weight="400" fill="var(--_text-muted)" dy="3.8499999999999996">uses</text>
<text x="1422.728" y="1274.6" font-size="11" text-anchor="middle" font-weight="400" fill="var(--_text-muted)" dy="3.8499999999999996">1</text>
<text x="1000.7780000000002" y="1448.8999999999999" font-size="11" text-anchor="middle" font-weight="400" fill="var(--_text-muted)" dy="3.8499999999999996">1</text>
<text x="1875.1063333333336" y="1322.75" font-size="11" text-anchor="middle" font-weight="400" fill="var(--_text-muted)" dy="3.8499999999999996">uses</text>
<text x="1641.5780000000002" y="1274.6" font-size="11" text-anchor="middle" font-weight="400" fill="var(--_text-muted)" dy="3.8499999999999996">1</text>
<text x="1879.8113333333336" y="1386.8999999999999" font-size="11" text-anchor="middle" font-weight="400" fill="var(--_text-muted)" dy="3.8499999999999996">1</text>
<text x="1490.9730000000002" y="1322.75" font-size="11" text-anchor="middle" font-weight="400" fill="var(--_text-muted)" dy="3.8499999999999996">uses</text>
<text x="1495.678" y="1274.6" font-size="11" text-anchor="middle" font-weight="400" fill="var(--_text-muted)" dy="3.8499999999999996">1</text>
<text x="1495.6780000000003" y="1386.8999999999999" font-size="11" text-anchor="middle" font-weight="400" fill="var(--_text-muted)" dy="3.8499999999999996">1</text>
<text x="2290.735666666667" y="834.4499999999999" font-size="11" text-anchor="middle" font-weight="400" fill="var(--_text-muted)" dy="3.8499999999999996">validates</text>
<text x="2140.039" y="1322.75" font-size="11" text-anchor="middle" font-weight="400" fill="var(--_text-muted)" dy="3.8499999999999996">creates</text>
<text x="63.239000000000004" y="1322.75" font-size="11" text-anchor="middle" font-weight="400" fill="var(--_text-muted)" dy="3.8499999999999996">creates</text>
<text x="2455.329" y="1536.8999999999999" font-size="11" text-anchor="middle" font-weight="400" fill="var(--_text-muted)" dy="3.8499999999999996">parses</text>
<text x="988.3510000000002" y="1751.05" font-size="11" text-anchor="middle" font-weight="400" fill="var(--_text-muted)" dy="3.8499999999999996">persists</text>
<text x="986.5690000000002" y="2275.35" font-size="11" text-anchor="middle" font-weight="400" fill="var(--_text-muted)" dy="3.8499999999999996">validates</text>
<text x="2115.3063333333334" y="2559.65" font-size="11" text-anchor="middle" font-weight="400" fill="var(--_text-muted)" dy="3.8499999999999996">uses</text>
<text x="899.3883333333337" y="2559.65" font-size="11" text-anchor="middle" font-weight="400" fill="var(--_text-muted)" dy="3.8499999999999996">uses</text>
<text x="1698.0300000000002" y="1751.05" font-size="11" text-anchor="middle" font-weight="400" fill="var(--_text-muted)" dy="3.8499999999999996">validates transitions</text>
<text x="2226.5303333333336" y="1322.75" font-size="11" text-anchor="middle" font-weight="400" fill="var(--_text-muted)" dy="3.8499999999999996">reads</text>
<text x="629.481666666667" y="1322.75" font-size="11" text-anchor="middle" font-weight="400" fill="var(--_text-muted)" dy="3.8499999999999996">throws</text>
<text x="285.2816666666667" y="1322.75" font-size="11" text-anchor="middle" font-weight="400" fill="var(--_text-muted)" dy="3.8499999999999996">throws</text>
<text x="516.7773333333337" y="1322.75" font-size="11" text-anchor="middle" font-weight="400" fill="var(--_text-muted)" dy="3.8499999999999996">handles 404</text>
<text x="168.17733333333354" y="1322.75" font-size="11" text-anchor="middle" font-weight="400" fill="var(--_text-muted)" dy="3.8499999999999996">handles 403</text>
</svg>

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
  <table>
    <thead>
      <tr>
        <th align="left">Member</th>
        <th align="left">Role</th>
        <th align="left">GitHub</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><strong>Jermaine Encinares</strong></td>
        <td><em>[Add Role]</em></td>
        <td><a href="https://github.com/username">@username</a></td>
      </tr>
      <tr>
        <td><strong>Jethro R. Verena</strong></td>
        <td><em>[Add Role]</em></td>
        <td><a href="https://github.com/username">@username</a></td>
      </tr>
      <tr>
        <td><strong>Arishcia Mae S. Ellamil</strong></td>
        <td><em>[Add Role]</em></td>
        <td><a href="https://github.com/username">@username</a></td>
      </tr>
    </tbody>
  </table>
</div>

<hr />

<h2 id="-acknowledgment">🙏 Acknowledgment</h2>

<p>
  We would like to express our sincere gratitude to our instructor, <strong>Ms. Fatima Marie P. Agdon</strong>, for her guidance, clear instructions, constructive feedback, and continuous support throughout the development of Campus LostLink in <strong>OOP 101</strong>. Her lessons helped us understand how to organize and apply Object-Oriented Programming principles in a real, working application.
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
