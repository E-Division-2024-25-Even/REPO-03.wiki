<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Claw Machine - Motor Sizing Report</title>
  <style>
    body {
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      background: #f2f4f8;
      color: #333;
      padding: 2rem;
      line-height: 1.6;
    }
    h1, h2 {
      color: #2c3e50;
    }
    table {
      width: 100%;
      border-collapse: collapse;
      margin: 1rem 0;
    }
    th, td {
      border: 1px solid #ccc;
      padding: 0.75rem;
      text-align: left;
    }
    th {
      background-color: #e3e7ed;
    }
    .section {
      background: white;
      padding: 1.5rem;
      margin-bottom: 2rem;
      box-shadow: 0 0 10px rgba(0,0,0,0.05);
      border-radius: 10px;
    }
    .note {
      background: #fff4e5;
      padding: 1rem;
      border-left: 5px solid #ffa502;
      margin: 1rem 0;
      border-radius: 6px;
    }
  </style>
</head>
<body>

  <h1>🎮 Claw Machine Project</h1>
  <h2>🔧 Motor Sizing & Adapter Selection</h2>

  <div class="section">
    <h3>Step 1: Load Estimation</h3>
    <table>
      <thead>
        <tr><th>Component</th><th>Approx. Weight (kg)</th></tr>
      </thead>
      <tbody>
        <tr><td>Metal Arm Gripper</td><td>0.055</td></tr>
        <tr><td>Metal Leads</td><td>0.040</td></tr>
        <tr><td>Foam / Acrylic Base</td><td>0.300</td></tr>
        <tr><td>L-Clamps + Bolts</td><td>0.250</td></tr>
        <tr><td>Nylon Rods + Misc.</td><td>0.100</td></tr>
        <tr><th>Total Load</th><th>~0.75 kg</th></tr>
      </tbody>
    </table>
  </div>

  <div class="section">
    <h3>Step 2: Torque Requirement (DC Motors)</h3>
    <p><strong>Assumptions:</strong></p>
    <ul>
      <li>Acceleration (a) = 1.5 m/s²</li>
      <li>Radius (r) = 2.5 cm = 0.025 m</li>
      <li>Mass (m) = 0.75 kg</li>
    </ul>
    <p>Force: F = m × a = 0.75 × 1.5 = <strong>1.125 N</strong></p>
    <p>Torque: T = F × r = 1.125 × 0.025 = <strong>0.0281 Nm = 28.1 mNm</strong></p>
    <p>With Safety Factor ×3 → <strong>T<sub>req</sub> ≈ 84.3 mNm</strong></p>

    <div class="note">
      ✅ 60 RPM Motor Torque (1.2 kg·cm = 117.7 mNm) is sufficient!
    </div>
  </div>

  <div class="section">
    <h3>Step 3: Servo Motor – MG996R</h3>
    <ul>
      <li>Torque: 0.92 Nm</li>
      <li>Voltage: 4.8–7.2V</li>
      <li>Current: 0.5–2.5A (avg. 1A)</li>
    </ul>
    <p>Capable of handling the 55g gripper load efficiently.</p>
  </div>

  <div class="section">
    <h3>Step 4: Adapter Selection</h3>
    <table>
      <thead>
        <tr><th>Device</th><th>Voltage</th><th>Current</th><th>Quantity</th><th>Total Current</th></tr>
      </thead>
      <tbody>
        <tr><td>60 RPM DC Motors</td><td>12V</td><td>~0.3 A</td><td>2</td><td>0.6 A</td></tr>
        <tr><td>MG996R Servo</td><td>5–6V</td><td>~1 A</td><td>1</td><td>1 A</td></tr>
        <tr><th colspan="4">Total Current (w/ Buffer)</th><th>~2.4 A</th></tr>
      </tbody>
    </table>
    <div class="note">
      ✅ Recommended Adapter: <strong>12V, 3A DC</strong>  
      🔄 Use buck converter (UBEC) to power servo from 12V safely
    </div>
  </div>

</body>
</html>
