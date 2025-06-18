<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Motor Sizing & Adapter Selection</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      padding: 20px;
      background-color: #f9f9f9;
      line-height: 1.6;
    }
    h2, h3 {
      color: #2c3e50;
      margin-top: 30px;
    }
    ul {
      padding-left: 20px;
    }
    li {
      margin-bottom: 6px;
    }
    table {
      border-collapse: collapse;
      width: 100%;
      margin-top: 10px;
    }
    table, th, td {
      border: 1px solid #ccc;
    }
    th, td {
      padding: 10px;
      text-align: left;
    }
    .highlight {
      font-weight: bold;
      color: #2a7ae2;
    }
    hr {
      margin: 25px 0;
      border: none;
      border-top: 1px solid #ccc;
    }
  </style>
</head>
<body>

  <h2>🔧 MOTOR SIZING & ADAPTER SELECTION</h2>

  <h3>LOAD ESTIMATION</h3>
  <ul>
    <li>Metal Arm Gripper = 55g</li>
    <li>Metal Leads = 40g</li>
    <li>Foam/Acrylic Load ≈ 300g</li>
    <li>L-Clamps + Nuts/Bolts ≈ 250g</li>
    <li>Nylon Rods + Others ≈ 100g</li>
  </ul>
  <p class="highlight">Total Load ≈ 0.75 kg</p>

  <hr>

  <h3>TORQUE CALCULATION</h3>
  <p>Force (F) = m × a = 0.75 kg × 1.5 m/s² = <strong>1.125 N</strong></p>
  <p>(Assuming acceleration <strong>a = 1.5 m/s²</strong> for moderate speed)</p>
  <p>Radius (r) = 0.025 m</p>
  <p>Torque (T) = F × r = 1.125 × 0.025 = <strong>0.0281 Nm = 28.1 mNm</strong></p>
  <p class="highlight">Safety Factor = 3 ⇒ T<sub>required</sub> = 28.1 × 3 = 84.3 mNm</p>

  <hr>

  <h3>MOTOR USED</h3>
  <ul>
    <li>
      <strong>2 × 60 RPM 12V DC Motors</strong><br>
      Torque ≈ 1.2 kg·cm = 117.7 mNm<br>
      ✅ <strong>Sufficient for Application</strong>
    </li>
  </ul>

  <hr>

  <h3>SERVO MOTOR</h3>
  <ul>
    <li>
      <strong>MG996R Servo Motor</strong><br>
      Torque: 10 kg·cm<br>
      Voltage: 4.8V – 7.2V<br>
      Stall Current: ~2.5A, Typical: ~0.9A<br>
      ✅ <strong>Suitable for Gripper Operation</strong>
    </li>
  </ul>

  <hr>

  <h3>POWER SUPPLY</h3>
  <ul>
    <li>2 × 60 RPM DC Motors = 0.3A × 2 = 0.6A</li>
    <li>1 × MG996R Servo Motor = ~1A average (up to 2.5A stall)</li>
    <li>Buffer = 50%</li>
  </ul>
  <p class="highlight">Total Current Requirement ≈ 1.6A ⇒ Recommended Adapter = 12V, 3A</p>

  <hr>

  <h3>FINAL SELECTION</h3>
  <table>
    <tr>
      <th>Component</th>
      <th>Selection</th>
    </tr>
    <tr>
      <td>Motors</td>
      <td>2 × 60 RPM DC Motors (12V)</td>
    </tr>
    <tr>
      <td>Servo Motor</td>
      <td>MG996R (10 kg·cm, 4.8–7.2V)</td>
    </tr>
    <tr>
      <td>Power Adapter</td>
      <td>12V, 3A DC Adapter</td>
    </tr>
  </table>

</body>
</html>
