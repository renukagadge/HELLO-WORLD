
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Underwriting Workspace</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: Arial, sans-serif;
}

body {
    background: #ffffff;
    color: #111111;
}

/* Header */
.header {
    height: 83px;
    padding: 0 30px;
    border: 1px solid #e5e5e5;
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.header h1 {
    font-size: 28px;
    font-weight: 600;
}

.date-time {
    color: #858585;
    font-size: 18px;
}

/* Main Container */
.container {
    padding: 38px 30px;
}

/* Statistics */
.stats {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 20px;
    margin-bottom: 43px;
}

.stat-card {
    border: 1px solid #e2e2e2;
    border-radius: 12px;
    padding: 25px;
    min-height: 151px;
}

.stat-heading {
    display: flex;
    align-items: center;
    gap: 14px;
    color: #858585;
    font-size: 18px;
    margin-bottom: 20px;
}

.stat-icon {
    width: 40px;
    height: 40px;
    display: flex;
    align-items: center;
    justify-content: center;
    border-radius: 10px;
    font-size: 21px;
}

.green {
    background: #e6f8ef;
    color: #16a34a;
}

.orange {
    background: #fff4e5;
    color: #e58a00;
}

.blue {
    background: #eaf2ff;
    color: #2875df;
}

.stat-value {
    font-size: 36px;
    font-weight: 400;
}

.stat-value small {
    font-size: 18px;
    color: #777;
}

/* Section Heading */
.section-title {
    font-size: 21px;
    font-weight: 600;
    margin-bottom: 23px;
}

/* Policy Card */
.policy-card {
    border: 1px solid #e2e2e2;
    border-radius: 12px;
    padding: 39px;
}

.policy-header {
    display: flex;
    justify-content: space-between;
    align-items: flex-start;
    margin-bottom: 44px;
}

.policy-info {
    display: flex;
    align-items: center;
    gap: 15px;
}

.policy-icon {
    width: 49px;
    height: 49px;
    background: #f2f2f2;
    border-radius: 10px;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 24px;
}

.policy-info h2 {
    font-size: 23px;
    margin-bottom: 5px;
}

.policy-info p {
    font-size: 18px;
    color: #858585;
}

.status {
    background: #fff5e8;
    border: 1px solid #f5dfb9;
    color: #b76b13;
    border-radius: 12px;
    padding: 13px 16px;
    font-size: 18px;
}

/* Progress */
.progress-heading {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 14px;
}

.progress-heading span:first-child {
    color: #858585;
    font-size: 18px;
}

.progress-heading strong {
    font-size: 36px;
    font-weight: 400;
}

.progress-bar {
    width: 100%;
    height: 10px;
    background: #eeeeef;
    border-radius: 20px;
    overflow: hidden;
}

.progress-fill {
    width: 30%;
    height: 100%;
    background: #080717;
}

/* Policy Details */
.policy-details {
    border-top: 1px solid #e5e5e5;
    margin-top: 29px;
    padding-top: 33px;
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 20px;
}

.detail-label {
    color: #858585;
    font-size: 18px;
    margin-bottom: 12px;
}

.detail-value {
    font-size: 18px;
    font-weight: 500;
}

/* CTA */
.continue-btn {
    width: 100%;
    margin-top: 20px;
    padding: 21px;
    background: #050414;
    color: #ffffff;
    border: none;
    border-radius: 12px;
    font-size: 18px;
    font-weight: 600;
    cursor: pointer;
    transition: background 0.2s;
}

.continue-btn:hover {
    background: #25223e;
}

.arrow {
    margin-left: 10px;
    font-size: 23px;
}

/* Responsive */
@media (max-width: 768px) {
    .header {
        height: auto;
        padding: 20px;
        flex-direction: column;
        align-items: flex-start;
        gap: 10px;
    }

    .header h1 {
        font-size: 23px;
    }

    .date-time {
        font-size: 13px;
    }

    .container {
        padding: 25px 18px;
    }

    .stats {
        grid-template-columns: 1fr;
        gap: 15px;
    }

    .policy-card {
        padding: 22px;
    }

    .policy-header {
        flex-direction: column;
        gap: 20px;
        margin-bottom: 35px;
    }

    .policy-info h2 {
        font-size: 19px;
    }

    .policy-info p {
        font-size: 15px;
    }

    .policy-details {
        grid-template-columns: 1fr;
        gap: 25px;
    }

    .progress-heading strong {
        font-size: 28px;
    }
}
</style>
</head>

<body>

<header class="header">
    <h1>Underwriting Workspace</h1>
    <div class="date-time">
        Thursday, April 9, 2026 &nbsp;•&nbsp; 1:23:18 PM
    </div>
</header>

<main class="container">

    <!-- Dashboard Statistics -->
    <section class="stats">

        <div class="stat-card">
            <div class="stat-heading">
                <div class="stat-icon green">✓</div>
                Active Policies
            </div>
            <div class="stat-value">12</div>
        </div>

        <div class="stat-card">
            <div class="stat-heading">
                <div class="stat-icon orange">◷</div>
                Pending Review
            </div>
            <div class="stat-value">3</div>
        </div>

        <div class="stat-card">
            <div class="stat-heading">
                <div class="stat-icon blue">→</div>
                Avg. Processing Time
            </div>
            <div class="stat-value">
                2.4<small>days</small>
            </div>
        </div>

    </section>

    <!-- Current Policy -->
    <h2 class="section-title">Current Policy</h2>

    <section class="policy-card">

        <div class="policy-header">

            <div class="policy-info">
                <div class="policy-icon">♙</div>

                <div>
                    <h2>Underwriting Progress</h2>
                    <p>Policy UW-2026-04-0847</p>
                </div>
            </div>

            <div class="status">ⓘ In Progress</div>

        </div>

        <!-- Completion Progress -->
        <div class="progress-heading">
            <span>Completion</span>
            <strong>30%</strong>
        </div>

        <div class="progress-bar">
            <div class="progress-fill"></div>
        </div>

        <!-- Policy Details -->
        <div class="policy-details">

            <div>
                <div class="detail-label">Documents</div>
                <div class="detail-value">4 of 6</div>
            </div>

            <div>
                <div class="detail-label">Risk Assessment</div>
                <div class="detail-value">In Review</div>
            </div>

            <div>
                <div class="detail-label">Approval Stage</div>
                <div class="detail-value">Pending</div>
            </div>

        </div>

    </section>

    <!-- Continue Button -->
    <button class="continue-btn"
        onclick="continueUnderwriting()">
        Continue Underwriting
        <span class="arrow">→</span>
    </button>

</main>

<script>
function continueUnderwriting() {
    alert("Continuing Underwriting Process...");
}
</script>

</body>
</html>
