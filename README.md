# Shivamdhakar
Ca foundation sallybus tracker 
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>CA Balance Tracker - Study Progress & Mock Test Log</title>
  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Chart.js for Trend Graph -->
  <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
  <!-- Custom CSS -->
  <link rel="stylesheet" href="style.css">
</head>
<body class="bg-slate-950 text-slate-100 min-h-screen flex flex-col font-sans antialiased">

  <!-- Header / Navigation -->
  <header class="bg-slate-900 border-b border-slate-800 sticky top-0 z-40 shadow-md">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex items-center justify-between h-16">
        <div class="flex items-center space-x-3">
          <div class="w-10 h-10 rounded-xl bg-gradient-to-tr from-blue-600 to-indigo-500 flex items-center justify-center font-extrabold text-white text-lg shadow-lg">
            CA
          </div>
          <div>
            <div class="flex items-center space-x-2">
              <span class="font-bold text-lg text-white">CA Balance Tracker</span>
              <span class="bg-blue-500/20 text-blue-400 text-xs px-2 py-0.5 rounded-full font-medium border border-blue-500/30">Foundation</span>
            </div>
            <p class="text-xs text-slate-400 hidden sm:block">Track Study Progress & Test Trajectory</p>
          </div>
        </div>

        <nav class="flex items-center space-x-2 text-xs font-semibold">
          <button onclick="switchTab('dashboard')" id="nav-dashboard" class="nav-btn px-3 py-2 rounded-lg bg-blue-600 text-white">Dashboard</button>
          <button onclick="switchTab('syllabus')" id="nav-syllabus" class="nav-btn px-3 py-2 rounded-lg text-slate-300 hover:bg-slate-800">Syllabus</button>
          <button onclick="switchTab('tests')" id="nav-tests" class="nav-btn px-3 py-2 rounded-lg text-slate-300 hover:bg-slate-800">Tests</button>
        </nav>
      </div>
    </div>
  </header>

  <!-- Main Container -->
  <main className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-8 flex-grow space-y-8 w-full">
    
    <!-- View 1: Dashboard -->
    <div id="tab-dashboard" class="tab-content space-y-6">
      
      <!-- Summary Cards Grid -->
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
        
        <div class="bg-slate-900 border border-slate-800 p-5 rounded-2xl">
          <span class="text-xs font-semibold uppercase text-slate-400 block mb-1">Syllabus Completed</span>
          <div class="flex items-baseline gap-2">
            <span id="dash-syllabus-pct" class="text-3xl font-extrabold text-white">0%</span>
            <span id="dash-syllabus-chaps" class="text-xs text-slate-400">(0/47 chapters)</span>
          </div>
          <div class="w-full bg-slate-800 rounded-full h-2 mt-3 overflow-hidden">
            <div id="dash-syllabus-bar" class="bg-blue-500 h-2 rounded-full transition-all duration-300" style="width: 0%"></div>
          </div>
        </div>

        <div class="bg-slate-900 border border-slate-800 p-5 rounded-2xl">
          <span class="text-xs font-semibold uppercase text-slate-400 block mb-1">Tests Given</span>
          <div class="flex items-baseline gap-2">
            <span id="dash-tests-count" class="text-3xl font-extrabold text-white">0</span>
            <span id="dash-tests-passed" class="text-xs text-emerald-400 font-medium">(0 Passed)</span>
          </div>
          <p class="text-xs text-slate-400 mt-2">Logged in localStorage</p>
        </div>

        <div class="bg-slate-900 border border-slate-800 p-5 rounded-2xl">
          <span class="text-xs font-semibold uppercase text-slate-400 block mb-1">Average Score %</span>
          <div class="flex items-baseline gap-2">
            <span id="dash-avg-score" class="text-3xl font-extrabold text-white">0%</span>
          </div>
          <p class="text-xs text-slate-400 mt-2">Overall Mock Average</p>
        </div>

        <div class="bg-slate-900 border border-slate-800 p-5 rounded-2xl">
          <span class="text-xs font-semibold uppercase text-amber-400 block mb-1">Attempts to 100%</span>
          <div class="flex items-baseline gap-2">
            <span id="dash-predictor-attempts" class="text-3xl font-extrabold text-amber-400">~0 Tests</span>
          </div>
          <p id="dash-predictor-rate" class="text-xs text-slate-400 mt-2">Linear Trajectory Projection</p>
        </div>

      </div>

      <!-- Predictor Banner -->
      <div class="bg-slate-900 border border-amber-500/30 rounded-2xl p-6">
        <h3 class="text-lg font-bold text-white mb-1">"Attempts to 100%" Predictor Projection</h3>
        <p id="predictor-message" class="text-xs text-slate-300 leading-relaxed mb-3">
          Log mock test scores to calculate your trajectory to 100%.
        </p>
        <p class="text-[11px] text-slate-400 border-t border-slate-800 pt-2">
          Note: Simple linear mathematical estimation based on recent test trend rate.
        </p>
      </div>

      <!-- Chart Section -->
      <div class="bg-slate-900 border border-slate-800 p-6 rounded-2xl">
        <h3 class="text-base font-bold text-white mb-4">Test Score Trend Chart</h3>
        <div class="h-64 relative">
          <canvas id="scoreChart"></canvas>
        </div>
      </div>

    </div>

    <!-- View 2: Syllabus -->
    <div id="tab-syllabus" class="tab-content hidden space-y-6">
      <div class="bg-slate-900 border border-slate-800 p-6 rounded-2xl space-y-4">
        <div class="flex flex-col sm:flex-row items-center justify-between gap-4">
          <h2 class="text-xl font-bold text-white">Subject-wise Syllabus Tracker</h2>
          <div id="subject-tabs" class="flex gap-2">
            <!-- Rendered by JS -->
          </div>
        </div>
        <div id="chapter-list" class="space-y-2 pt-4 border-t border-slate-800">
          <!-- Rendered by JS -->
        </div>
      </div>
    </div>

    <!-- View 3: Tests -->
    <div id="tab-tests" class="tab-content hidden space-y-6">
      
      <!-- Add Test Form -->
      <div class="bg-slate-900 border border-slate-800 p-6 rounded-2xl space-y-4">
        <h3 class="text-lg font-bold text-white">Add New Mock Test Entry</h3>
        <form id="test-form" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-5 gap-3 text-xs">
          <div>
            <label class="block text-slate-300 font-semibold mb-1">Subject</label>
            <select id="form-subject" class="w-full bg-slate-800 border border-slate-700 rounded-lg p-2 text-white"></select>
          </div>
          <div>
            <label class="block text-slate-300 font-semibold mb-1">Test Name</label>
            <input type="text" id="form-name" required placeholder="e.g. Mock Test 1" class="w-full bg-slate-800 border border-slate-700 rounded-lg p-2 text-white">
          </div>
          <div>
            <label class="block text-slate-300 font-semibold mb-1">Total Marks</label>
            <input type="number" id="form-total" value="100" min="1" class="w-full bg-slate-800 border border-slate-700 rounded-lg p-2 text-white">
          </div>
          <div>
            <label class="block text-slate-300 font-semibold mb-1">Marks Obtained</label>
            <input type="number" id="form-obtained" required min="0" placeholder="0" class="w-full bg-slate-800 border border-slate-700 rounded-lg p-2 text-white">
          </div>
          <div class="flex items-end">
            <button type="submit" class="w-full bg-blue-600 hover:bg-blue-500 text-white font-bold p-2 rounded-lg transition-colors">
              Save Test
            </button>
          </div>
        </form>
      </div>

      <!-- Test Table -->
      <div class="bg-slate-900 border border-slate-800 rounded-2xl overflow-hidden">
        <div class="overflow-x-auto">
          <table class="w-full text-left text-xs">
            <thead class="bg-slate-950 text-slate-400 font-bold border-b border-slate-800 uppercase">
              <tr>
                <th class="p-3">Date</th>
                <th class="p-3">Subject</th>
                <th class="p-3">Test Name</th>
                <th class="p-3 text-center">Marks</th>
                <th class="p-3 text-center">% Score</th>
                <th class="p-3 text-right">Action</th>
              </tr>
            </thead>
            <tbody id="test-table-body" class="divide-y divide-slate-800">
              <!-- Rendered by JS -->
            </tbody>
          </table>
        </div>
      </div>

    </div>

  </main>

  <!-- Mandatory Footer -->
  <footer class="bg-slate-900 border-t border-slate-800 text-slate-400 py-6 px-4 text-center text-xs mt-12">
    <div class="max-w-7xl mx-auto flex flex-col sm:flex-row items-center justify-between gap-3">
      <p>CA Balance Tracker • ICAI Foundation Prep</p>
      <p class="font-bold text-slate-200 bg-slate-800 px-3 py-1 rounded-lg border border-slate-700">
        Developed by Shivam Dhakar
      </p>
    </div>
  </footer>

  <!-- Custom JavaScript -->
  <script src="script.js"></script>
</body>
</html>
