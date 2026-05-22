<!DOCTYPE html>
<html lang="en">

<head>

  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>

  <title>RecruitFlow - Smart Interview Scheduler</title>

  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">

  <style>

    *{
      margin:0;
      padding:0;
      box-sizing:border-box;
      font-family:'Inter',sans-serif;
    }

    body{
      background:#f1f5f9;
      color:#0f172a;
    }

    .container{
      display:flex;
      min-height:100vh;
    }

    /* SIDEBAR */

    .sidebar{
      width:260px;
      background:#0f172a;
      color:white;
      padding:25px;
    }

    .logo h1{
      font-size:30px;
      font-weight:800;
    }

    .logo p{
      color:#94a3b8;
      margin-top:8px;
      font-size:14px;
    }

    .menu{
      margin-top:40px;
    }

    .menu button{
      width:100%;
      padding:14px;
      border:none;
      border-radius:14px;
      background:transparent;
      color:#cbd5e1;
      margin-bottom:10px;
      text-align:left;
      cursor:pointer;
      font-size:15px;
      transition:0.3s;
      font-weight:500;
    }

    .menu button:hover,
    .menu .active{
      background:#4f46e5;
      color:white;
    }

    /* MAIN */

    .main{
      flex:1;
      padding:30px;
    }

    .topbar{
      background:white;
      border-radius:24px;
      padding:25px;
      margin-bottom:30px;
      display:flex;
      justify-content:space-between;
      align-items:center;
      flex-wrap:wrap;
      gap:20px;
      box-shadow:0 2px 10px rgba(0,0,0,0.05);
    }

    .topbar h2{
      font-size:28px;
      margin-bottom:6px;
    }

    .topbar p{
      color:#64748b;
    }

    .top-actions{
      display:flex;
      gap:12px;
      flex-wrap:wrap;
    }

    .top-actions input{
      padding:12px;
      border-radius:12px;
      border:1px solid #cbd5e1;
      width:240px;
    }

    .primary-btn{
      border:none;
      background:#4f46e5;
      color:white;
      padding:12px 18px;
      border-radius:12px;
      cursor:pointer;
      font-weight:600;
    }

    /* DASHBOARD */

    .stats-grid{
      display:grid;
      grid-template-columns:repeat(auto-fit,minmax(220px,1fr));
      gap:20px;
      margin-bottom:30px;
    }

    .stat-card{
      background:white;
      padding:25px;
      border-radius:24px;
      box-shadow:0 2px 10px rgba(0,0,0,0.05);
    }

    .stat-card p{
      color:#64748b;
      margin-bottom:10px;
      font-size:14px;
    }

    .stat-card h3{
      font-size:42px;
    }

    /* TABLE */

    .card{
      background:white;
      border-radius:24px;
      padding:25px;
      overflow:auto;
      box-shadow:0 2px 10px rgba(0,0,0,0.05);
    }

    table{
      width:100%;
      border-collapse:collapse;
    }

    table th,
    table td{
      padding:16px;
      text-align:left;
      border-bottom:1px solid #e2e8f0;
      font-size:14px;
    }

    table th{
      color:#64748b;
      background:#f8fafc;
    }

    .status{
      padding:6px 12px;
      border-radius:20px;
      font-size:12px;
      font-weight:600;
    }

    .pending{
      background:#fef3c7;
      color:#92400e;
    }

    .manager{
      background:#dbeafe;
      color:#1d4ed8;
    }

    .hr{
      background:#ede9fe;
      color:#6d28d9;
    }

    .offered{
      background:#dcfce7;
      color:#166534;
    }

    .rejected{
      background:#fee2e2;
      color:#b91c1c;
    }

    .action-btn{
      padding:10px 14px;
      border:none;
      border-radius:10px;
      cursor:pointer;
      margin-right:8px;
      font-size:13px;
      font-weight:600;
    }

    .schedule-btn{
      background:#eef2ff;
      color:#4f46e5;
    }

    /* MODAL */

    .modal-overlay{
      display:none;
      position:fixed;
      inset:0;
      background:rgba(0,0,0,0.5);
      z-index:999;
      align-items:center;
      justify-content:center;
      padding:20px;
      overflow-y:auto;
    }

    .modal{
      background:white;
      width:100%;
      max-width:550px;
      border-radius:24px;
      padding:30px;
      max-height:90vh;
      overflow-y:auto;
    }

    .modal h2{
      margin-bottom:20px;
    }

    .form-group{
      margin-bottom:18px;
    }

    .form-group label{
      display:block;
      margin-bottom:8px;
      font-size:14px;
      font-weight:600;
    }

    .form-group input,
    .form-group select{
      width:100%;
      padding:12px;
      border:1px solid #cbd5e1;
      border-radius:12px;
    }

    .modal-actions{
      display:flex;
      gap:12px;
      margin-top:20px;
    }

    .secondary-btn{
      flex:1;
      padding:12px;
      border:none;
      border-radius:12px;
      background:#e2e8f0;
      cursor:pointer;
      font-weight:600;
    }

    .page{
      display:none;
    }

    .page.active{
      display:block;
    }

    @media(max-width:1000px){

      .sidebar{
        display:none;
      }

    }

  </style>

</head>

<body>

<div class="container">

  <!-- SIDEBAR -->

  <aside class="sidebar">

    <div class="logo">
      <h1>RecruitFlow</h1>
      <p>Interview Scheduling Platform</p>
    </div>

    <div class="menu">

      <button class="active"
              onclick="showPage('dashboardPage',this)">
        Dashboard
      </button>

      <button onclick="showPage('candidatePage',this)">
        Candidates
      </button>

      <button>
        Interview Calendar
      </button>

      <button>
        Reports
      </button>

      <button>
        Settings
      </button>

    </div>

  </aside>

  <!-- MAIN -->

  <main class="main">

    <!-- DASHBOARD PAGE -->

    <div id="dashboardPage" class="page active">

      <div class="topbar">

        <div>
          <h2>Interview Scheduler Dashboard</h2>
          <p>Live recruiter pipeline synced with candidate data</p>
        </div>

        <div class="top-actions">

          <input type="text"
                 placeholder="Search candidates...">

          <button class="primary-btn"
                  onclick="openCandidateModal()">

            + Add New Candidate

          </button>

        </div>

      </div>

      <!-- DASHBOARD STATS -->

      <div class="stats-grid">

        <div class="stat-card">
          <p>No. of Interviews Scheduled</p>
          <h3 id="scheduledCount">0</h3>
        </div>

        <div class="stat-card">
          <p>No. of Candidates at Manager Stage</p>
          <h3 id="managerCount">0</h3>
        </div>

        <div class="stat-card">
          <p>No. of Rejects at Manager Stage</p>
          <h3 id="rejectCount">0</h3>
        </div>

        <div class="stat-card">
          <p>No. of Candidates at HR Stage</p>
          <h3 id="hrCount">0</h3>
        </div>

        <div class="stat-card">
          <p>No. of Candidates Offered</p>
          <h3 id="offerCount">0</h3>
        </div>

      </div>

    </div>

    <!-- CANDIDATES PAGE -->

    <div id="candidatePage" class="page">

      <div class="topbar">

        <div>
          <h2>All Candidates</h2>
          <p>All created candidates with complete recruiter information</p>
        </div>

      </div>

      <div class="card">

        <table>

          <thead>

            <tr>

              <th>Candidate Name</th>
              <th>Email Address</th>
              <th>Mobile Number</th>
              <th>Skill Set</th>
              <th>Location</th>
              <th>Status</th>
              <th>Actions</th>

            </tr>

          </thead>

          <tbody id="candidateTableBody">

          </tbody>

        </table>

      </div>

    </div>

  </main>

</div>

<!-- ADD CANDIDATE MODAL -->

<div class="modal-overlay" id="candidateModal">

  <div class="modal">

    <h2>Add New Candidate</h2>

    <div class="form-group">
      <label>Candidate Name</label>
      <input type="text" id="candidateName">
    </div>

    <div class="form-group">
      <label>Email Address</label>
      <input type="email" id="candidateEmail">
    </div>

    <div class="form-group">
      <label>Mobile Number</label>
      <input type="tel" id="candidateMobile">
    </div>

    <div class="form-group">
      <label>Skill Set</label>
      <input type="text" id="candidateSkill">
    </div>

    <div class="form-group">
      <label>Location</label>
      <input type="text" id="candidateLocation">
    </div>

    <div class="form-group">
      <label>Candidate Status</label>

      <select id="candidateStatus">

        <option value="Pending">Pending</option>
        <option value="Manager Stage">Manager Stage</option>
        <option value="HR Stage">HR Stage</option>
        <option value="Offered">Offered</option>
        <option value="Rejected at Manager Stage">
          Rejected at Manager Stage
        </option>

      </select>

    </div>

    <div class="modal-actions">

      <button class="primary-btn"
              style="flex:1"
              onclick="addCandidate()">

        Save Candidate

      </button>

      <button class="secondary-btn"
              onclick="closeCandidateModal()">

        Cancel

      </button>

    </div>

  </div>

</div>

<!-- SCHEDULE MODAL -->

<div class="modal-overlay" id="scheduleModal">

  <div class="modal">

    <h2>Schedule Interview</h2>

    <div class="form-group">

      <label>Candidate Name</label>

      <input type="text"
             id="scheduledCandidate"
             readonly>

    </div>

    <div class="form-group">

      <label>Candidate Email</label>

      <input type="text"
             id="scheduledEmail"
             readonly>

    </div>

    <div class="form-group">

      <label>Interview Round</label>

      <select id="interviewRound">

        <option value="">Select Interview Round</option>

        <option>Technical Interview - 1</option>
        <option>Technical Interview - 2</option>
        <option>Manager Interview</option>
        <option>HR Interview</option>

      </select>

    </div>

    <div class="form-group">

      <label>Interview Date</label>

      <input type="date"
             id="interviewDate">

    </div>

    <div class="form-group">

      <label>Interview Time</label>

      <input type="time"
             id="interviewTime">

    </div>

    <div class="form-group">

      <label>Interviewer Email ID</label>

      <input type="email"
             id="interviewerEmail"
             placeholder="Enter interviewer email">

    </div>

    <div class="form-group">

      <label>Interview Mode</label>

      <select id="interviewMode">

        <option>Virtual</option>
        <option>In-Person</option>

      </select>

    </div>

    <div class="modal-actions">

      <button class="primary-btn"
              style="flex:1"
              onclick="confirmInterviewSchedule()">

        Confirm Schedule

      </button>

      <button class="secondary-btn"
              onclick="closeScheduleModal()">

        Cancel

      </button>

    </div>

  </div>

</div>

<script>

  let candidates = [];

  let scheduledInterviews = 0;

  /* PAGE SWITCH */

  function showPage(pageId,button){

    document.querySelectorAll('.page')
      .forEach(page=>{

        page.classList.remove('active');

      });

    document.getElementById(pageId)
      .classList.add('active');

    document.querySelectorAll('.menu button')
      .forEach(btn=>{

        btn.classList.remove('active');

      });

    button.classList.add('active');

  }

  /* OPEN MODALS */

  function openCandidateModal(){

    document.getElementById('candidateModal')
      .style.display='flex';

  }

  function closeCandidateModal(){

    document.getElementById('candidateModal')
      .style.display='none';

  }

  function openScheduleModal(index){

    document.getElementById('scheduleModal')
      .style.display='flex';

    document.getElementById('scheduledCandidate')
      .value = candidates[index].name;

    document.getElementById('scheduledEmail')
      .value = candidates[index].email;

  }

  function closeScheduleModal(){

    document.getElementById('scheduleModal')
      .style.display='none';

  }

  /* ADD CANDIDATE */

  function addCandidate(){

    const name =
      document.getElementById('candidateName').value;

    const email =
      document.getElementById('candidateEmail').value;

    const mobile =
      document.getElementById('candidateMobile').value;

    const skill =
      document.getElementById('candidateSkill').value;

    const location =
      document.getElementById('candidateLocation').value;

    const status =
      document.getElementById('candidateStatus').value;

    if(
      name==='' ||
      email==='' ||
      mobile==='' ||
      skill==='' ||
      location===''
    ){

      alert('Please fill all candidate details');

      return;

    }

    candidates.push({

      name,
      email,
      mobile,
      skill,
      location,
      status

    });

    renderCandidates();

    updateDashboard();

    closeCandidateModal();

    document.getElementById('candidateName').value='';
    document.getElementById('candidateEmail').value='';
    document.getElementById('candidateMobile').value='';
    document.getElementById('candidateSkill').value='';
    document.getElementById('candidateLocation').value='';
    document.getElementById('candidateStatus').selectedIndex=0;

  }

  /* RENDER CANDIDATES */

  function renderCandidates(){

    const table =
      document.getElementById('candidateTableBody');

    table.innerHTML='';

    candidates.forEach((candidate,index)=>{

      let statusClass = 'pending';

      if(candidate.status === 'Manager Stage'){
        statusClass='manager';
      }

      if(candidate.status === 'HR Stage'){
        statusClass='hr';
      }

      if(candidate.status === 'Offered'){
        statusClass='offered';
      }

      if(candidate.status === 'Rejected at Manager Stage'){
        statusClass='rejected';
      }

      table.innerHTML += `

        <tr>

          <td>${candidate.name}</td>

          <td>${candidate.email}</td>

          <td>${candidate.mobile}</td>

          <td>${candidate.skill}</td>

          <td>${candidate.location}</td>

          <td>

            <span class="status ${statusClass}">

              ${candidate.status}

            </span>

          </td>

          <td>

            <button class="action-btn schedule-btn"
                    onclick="openScheduleModal(${index})">

              Schedule Interview

            </button>

          </td>

        </tr>

      `;

    });

  }

  /* UPDATE DASHBOARD */

  function updateDashboard(){

    let manager = 0;
    let rejected = 0;
    let hr = 0;
    let offered = 0;

    candidates.forEach(candidate=>{

      if(candidate.status === 'Manager Stage'){
        manager++;
      }

      if(candidate.status === 'Rejected at Manager Stage'){
        rejected++;
      }

      if(candidate.status === 'HR Stage'){
        hr++;
      }

      if(candidate.status === 'Offered'){
        offered++;
      }

    });

    document.getElementById('scheduledCount')
      .innerText = scheduledInterviews;

    document.getElementById('managerCount')
      .innerText = manager;

    document.getElementById('rejectCount')
      .innerText = rejected;

    document.getElementById('hrCount')
      .innerText = hr;

    document.getElementById('offerCount')
      .innerText = offered;

  }

  /* CONFIRM SCHEDULE */

  function confirmInterviewSchedule(){

    const candidate =
      document.getElementById('scheduledCandidate').value;

    const candidateEmail =
      document.getElementById('scheduledEmail').value;

    const round =
      document.getElementById('interviewRound').value;

    const date =
      document.getElementById('interviewDate').value;

    const time =
      document.getElementById('interviewTime').value;

    const interviewerEmail =
      document.getElementById('interviewerEmail').value;

    const mode =
      document.getElementById('interviewMode').value;

    if(
      round==='' ||
      date==='' ||
      time==='' ||
      interviewerEmail===''
    ){

      alert('Please fill all interview details');

      return;

    }

    const emailPattern =
      /^[^ ]+@[^ ]+\.[a-z]{2,}$/;

    if(!interviewerEmail.match(emailPattern)){

      alert('Please enter valid interviewer email');

      return;

    }

    scheduledInterviews++;

    updateDashboard();

    alert(
`Interview Scheduled Successfully

Candidate: ${candidate}

Interview Invite Sent To:
${candidateEmail}

Interview Round: ${round}
Interview Date: ${date}
Interview Time: ${time}
Interview Mode: ${mode}
Interviewer: ${interviewerEmail}`
    );

    closeScheduleModal();

    document.getElementById('interviewRound').selectedIndex=0;
    document.getElementById('interviewDate').value='';
    document.getElementById('interviewTime').value='';
    document.getElementById('interviewerEmail').value='';
    document.getElementById('interviewMode').selectedIndex=0;

  }

  /* INITIAL LOAD */

  updateDashboard();

</script>

</body>

</html>
