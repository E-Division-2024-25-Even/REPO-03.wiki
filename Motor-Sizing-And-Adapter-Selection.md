<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Arcade Machine Motor Sizing</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 20px;
            padding: 20px;
            background-color: #f4f4f4;
        }
        h2 {
            color: #333;
        }
        .section {
            background: #fff;
            padding: 15px;
            margin-bottom: 20px;
            border-radius: 5px;
            box-shadow: 2px 2px 10px rgba(0, 0, 0, 0.1);
        }
        table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 10px;
        }
        th, td {
            border: 1px solid #ddd;
            padding: 8px;
            text-align: left;
        }
        th {
            background-color: #333;
            color: #fff;
        }
    </style>
</head>
<body>

    <h2>✅ Updated Motor Sizing with Lead Screw Mechanism</h2>

    <div class="section">
        <h3>🔹 Key Assumptions:</h3>
        <ul>
            <li>Lead screw radius: 0.005 m (5 mm)</li>
            <li>Steel frame/platform + payload weight: ~1.5 kg</li>
            <li>Coefficient of friction (screw-nut): ~0.4</li>
            <li>Lead screw efficiency: ~30%</li>
            <li>Factor of Safety: 1.5</li>
            <li>Gravity = 9.8 m/s²</li>
        </ul>
    </div>

    <div class="section">
        <h3>⚙️ Step 1: Required Linear Force</h3>
        <p><strong>F = μ × m × g = 0.4 × 1.5 × 9.8 = 5.88 N</strong></p>
    </div>

    <div class="section">
        <h3>⚙️ Step 2: Torque for Lead Screw</h3>
        <p><strong>T = (F × d_m) / (2 × η)</strong></p>
        <p>Mean diameter ≈ 0.008 m</p>
        <p><strong>T = (5.88 × 0.008) / (2 × 0.3) = 0.0784 Nm</strong></p>
        <p>With factor of safety: <strong>T_final = 1.5 × 0.0784 = 0.1176 Nm</strong></p>
    </div>

    <div class="section">
        <h3>⚙️ Motor Power Calculation</h3>
        <p>For 60 RPM motor: <strong>ω = 2π × (60 / 60) = 6.28 rad/s</strong></p>
        <p><strong>P = T × ω = 0.1176 × 6.28 = 0.738 W</strong></p>
        <p><strong>I = P / 12 = 0.0615 A</strong></p>
        <p>Realistic current draw is still around <strong>0.5–1 A per motor under load.</strong></p>
    </div>

    <div class="section">
        <h3>⚙️ MG996R Servo (Metal Arm Gripper)</h3>
        <ul>
            <li>Torque needed: ~1.5–2 kg·cm (light grip)</li>
            <li>MG996R delivers 9.4 kg·cm (sufficient)</li>
            <li>Current draw: ~2.5 A peak at stall</li>
            <li>Voltage: 6V–7.2V</li>
        </ul>
    </div>

    <div class="section">
        <h3>🔋 Adapter Selection (Updated)</h3>
        <table>
            <tr>
                <th>Component</th>
                <th>Voltage</th>
                <th>Current Needed</th>
                <th>Adapter Suggestion</th>
            </tr>
            <tr>
                <td>2 x DC Motors (Lead Screw)</td>
                <td>12V</td>
                <td>~2 A total</td>
                <td>12V, 2A or 3A adapter</td>
            </tr>
            <tr>
                <td>1 x MG996R Servo (Gripper)</td>
                <td>6V</td>
                <td>2.5 A peak</td>
                <td>6V, 3A adapter or BEC + battery</td>
            </tr>
        </table>
    </div>

</body>
</html>