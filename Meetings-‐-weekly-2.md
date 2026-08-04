<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<title>Weekly Report - DentiFlow</title>
<style>
  :root {
    --bg: #0d1117;
    --bg-header: #161b22;
    --bg-row-a: #10151c;
    --bg-row-b: #0d1117;
    --border: #21262d;
    --text: #e6edf3;
    --text-dim: #9da7b3;
    --accent: #58a6ff;
  }
  * { box-sizing: border-box; }
  body {
    background: var(--bg);
    color: var(--text);
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Helvetica, Arial, sans-serif;
    margin: 0;
    padding: 32px;
  }
  h1 {
    font-size: 22px;
    font-weight: 700;
    margin: 0 0 24px 0;
    padding-bottom: 16px;
    border-bottom: 1px solid var(--border);
  }
  table {
    width: 100%;
    border-collapse: collapse;
    border: 1px solid var(--border);
  }
  th {
    background: var(--bg-header);
    text-align: left;
    padding: 14px 16px;
    font-size: 13px;
    color: var(--text);
    border: 1px solid var(--border);
    vertical-align: top;
  }
  td {
    padding: 16px;
    font-size: 13px;
    line-height: 1.6;
    color: var(--text-dim);
    border: 1px solid var(--border);
    vertical-align: top;
  }
  tr:nth-child(even) td { background: var(--bg-row-a); }
  tr:nth-child(odd) td { background: var(--bg-row-b); }
  td.member {
    color: var(--text);
    font-weight: 600;
    white-space: nowrap;
  }
  ul {
    margin: 0;
    padding-left: 18px;
  }
  li { margin-bottom: 8px; }
  li:last-child { margin-bottom: 0; }
  .no-issues { color: var(--text-dim); font-style: italic; }
</style>
</head>
<body>

<h1>Weekly Report (21/07 - 27/07) — DentiFlow, Sprint 1</h1>

<table>
  <thead>
    <tr>
      <th style="width:14%;">Team Member</th>
      <th style="width:29%;">1. Tasks Completed Last Week</th>
      <th style="width:29%;">2. Problems or Blockers</th>
      <th style="width:28%;">3. Plan for This Week</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td class="member">Samuel Salazar</td>
      <td>
        <ul>
          <li>Led the sprint planning session and coordinated the overall project organization.</li>
          <li>Defined and prioritized the Product Backlog.</li>
          <li>Prepared the Product Requirements Specification.</li>
          <li>Organized the GitHub Project and Wiki structure.</li>
          <li>Coordinated the technical planning for the MVP.</li>
        </ul>
      </td>
      <td>
        <span class="no-issues">No critical technical issues identified. Main challenge: keeping the MVP scope focused on the highest business value features for dental laboratories within the available development time.</span>
      </td>
      <td>
        <ul>
          <li>Complete the Software Requirements Specification (SRS).</li>
          <li>Finalize the Product Requirements documentation.</li>
          <li>Complete the Vision Board.</li>
          <li>Coordinate the design of the database model and software architecture.</li>
          <li>Configure the development environment.</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td class="member">Daniel Villegas</td>
      <td>
        <ul>
          <li>Participated in the definition and validation of product requirements.</li>
          <li>Contributed to backlog refinement.</li>
          <li>Collaborated in planning activities.</li>
        </ul>
      </td>
      <td>
        <span class="no-issues">No critical technical issues identified. Main challenge: maintaining a clear MVP scope focused on business value.</span>
      </td>
      <td>
        <ul>
          <li>Support the design of the first UI wireframes.</li>
          <li>Contribute to the definition of the software architecture.</li>
          <li>Begin implementing core MVP functionalities.</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td class="member">Santiago Meneses</td>
      <td>
        <ul>
          <li>Supported the requirements analysis.</li>
          <li>Participated in sprint planning.</li>
          <li>Reviewed project documentation.</li>
        </ul>
      </td>
      <td>
        <span class="no-issues">No critical technical issues identified. Main challenge: maintaining a clear MVP scope focused on business value.</span>
      </td>
      <td>
        <ul>
          <li>Support the database model design.</li>
          <li>Contribute to the Vision Board completion.</li>
          <li>Help configure the development environment.</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td class="member">Juan Fernando Duque</td>
      <td>
        <ul>
          <li>Collaborated in planning activities.</li>
          <li>Reviewed project documentation.</li>
          <li>Supported project organization.</li>
        </ul>
      </td>
      <td>
        <span class="no-issues">No critical technical issues identified. Main challenge: maintaining a clear MVP scope focused on business value.</span>
      </td>
      <td>
        <ul>
          <li>Support the first UI wireframes.</li>
          <li>Contribute to the SRS documentation.</li>
          <li>Help begin implementation of core MVP functionalities.</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

</body>
</html>