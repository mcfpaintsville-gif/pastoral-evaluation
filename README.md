<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Elder Pastor Evaluation Assessment</title>
    <style>
        body { font-family: Arial, sans-serif; max-width: 800px; margin: 0 auto; padding: 20px; background-color: #f9f9f9; }
        .form-section { margin-bottom: 30px; padding: 20px; background: white; border-radius: 8px; box-shadow: 0 2px 4px rgba(0,0,0,0.1); }
        .question { margin-bottom: 15px; }
        label { display: block; margin-bottom: 5px; font-weight: bold; }
        input[type="radio"] { margin-right: 5px; }
        .scale { display: flex; justify-content: space-around; }
        textarea { width: 100%; height: 80px; padding: 10px; border: 1px solid #ddd; border-radius: 4px; }
        button { background: #4CAF50; color: white; padding: 10px 20px; border: none; cursor: pointer; border-radius: 4px; font-size: 16px; }
        button:hover { background: #45a049; }
        h1, h2 { color: #333; }
        em { color: #666; }
    </style>
</head>
<body>
    <h1>Pastor Evaluation Assessment for Elders</h1>
    <p><em>This anonymous assessment is for mutual encouragement and growth. Reflect prayerfully (1 Timothy 4:12-16). Time period: Past 6 months.</em></p>

    <form id="evaluationForm" onsubmit="submitForm(event)">
        <!-- Preaching and Teaching Section -->
        <div class="form-section">
            <h2>1. Preaching and Teaching</h2>
            <div class="question">
                <label>The sermons align faithfully with Scripture and our church's confessional standards (e.g., Westminster Confession).</label>
                <div class="scale">
                    <label><input type="radio" name="q1" value="1"> 1 (Strongly Disagree)</label>
                    <label><input type="radio" name="q1" value="2"> 2</label>
                    <label><input type="radio" name="q1" value="3"> 3</label>
                    <label><input type="radio" name="q1" value="4"> 4</label>
                    <label><input type="radio" name="q1" value="5"> 5 (Strongly Agree)</label>
                </div>
            </div>
            <div class="question">
                <label>Messages are clear, applicable to daily life, and address the congregation's needs.</label>
                <div class="scale">
                    <label><input type="radio" name="q2" value="1"> 1</label>
                    <label><input type="radio" name="q2" value="2"> 2</label>
                    <label><input type="radio" name="q2" value="3"> 3</label>
                    <label><input type="radio" name="q2" value="4"> 4</label>
                    <label><input type="radio" name="q2" value="5"> 5</label>
                </div>
            </div>
            <div class="question">
                <label>The preaching style holds attention and communicates with passion and humility.</label>
                <div class="scale">
                    <label><input type="radio" name="q3" value="1"> 1</label>
                    <label><input type="radio" name="q3" value="2"> 2</label>
                    <label><input type="radio" name="q3" value="3"> 3</label>
                    <label><input type="radio" name="q3" value="4"> 4</label>
                    <label><input type="radio" name="q3" value="5"> 5</label>
                </div>
            </div>
            <div class="question">
                <label>Sermons effectively call for repentance, faith, and growth in Christ.</label>
                <div class="scale">
                    <label><input type="radio" name="q4" value="1"> 1</label>
                    <label><input type="radio" name="q4" value="2"> 2</label>
                    <label><input type="radio" name="q4" value="3"> 3</label>
                    <label><input type="radio" name="q4" value="4"> 4</label>
                    <label><input type="radio" name="q4" value="5"> 5</label>
                </div>
            </div>
            <div class="question">
                <label>I sense the Holy Spirit working through the preaching to transform lives.</label>
                <div class="scale">
                    <label><input type="radio" name="q5" value="1"> 1</label>
                    <label><input type="radio" name="q5" value="2"> 2</label>
                    <label><input type="radio" name="q5" value="3"> 3</label>
                    <label><input type="radio" name="q5" value="4"> 4</label>
                    <label><input type="radio" name="q5" value="5"> 5</label>
                </div>
            </div>
            <div class="question">
                <label>What is one strength in the pastor's preaching that we should celebrate and encourage?</label>
                <textarea name="strength1" placeholder="E.g., 'Relatable illustrations that make Scripture come alive.'"></textarea>
            </div>
            <div class="question">
                <label>What is one area for growth or suggestion (e.g., series topics, illustrations) that could enhance fruitfulness?</label>
                <textarea name="growth1" placeholder="E.g., 'More emphasis on application for young families.'"></textarea>
            </div>
            <div class="question">
                <label>How has a recent sermon personally blessed or challenged you?</label>
                <textarea name="impact1" placeholder="Share briefly..."></textarea>
            </div>
            <div class="question">
                <label>What will you pray for the pastor's preaching ministry this month?</label>
                <textarea name="prayer1" placeholder="E.g., 'Boldness in proclaiming the gospel.'"></textarea>
            </div>
        </div>

        <!-- Leadership and Shepherding Section -->
        <div class="form-section">
            <h2>2. Leadership and Shepherding</h2>
            <div class="question">
                <label>The pastor articulates a clear, biblically grounded vision for our church's mission and growth.</label>
                <div class="scale">
                    <label><input type="radio" name="q6" value="1"> 1</label>
                    <label><input type="radio" name="q6" value="2"> 2</label>
                    <label><input type="radio" name="q6" value="3"> 3</label>
                    <label><input type="radio" name="q6" value="4"> 4</label>
                    <label><input type="radio" name="q6" value="5"> 5</label>
                </div>
            </div>
            <div class="question">
                <label>The pastor values session input and fosters open, respectful dialogue in meetings.</label>
                <div class="scale">
                    <label><input type="radio" name="q7" value="1"> 1</label>
                    <label><input type="radio" name="q7" value="2"> 2</label>
                    <label><input type="radio" name="q7" value="3"> 3</label>
                    <label><input type="radio" name="q7" value="4"> 4</label>
                    <label><input type="radio" name="q7" value="5"> 5</label>
                </div>
            </div>
            <div class="question">
                <label>The pastor demonstrates compassionate shepherding, especially to the hurting or marginalized.</label>
                <div class="scale">
                    <label><input type="radio" name="q8" value="1"> 1</label>
                    <label><input type="radio" name="q8" value="2"> 2</label>
                    <label><input type="radio" name="q8" value="3"> 3</label>
                    <label><input type="radio" name="q8" value="4"> 4</label>
                    <label><input type="radio" name="q8" value="5"> 5</label>
                </div>
            </div>
            <div class="question">
                <label>The pastor manages time, resources, and staff/delegation effectively for kingdom advance.</label>
                <div class="scale">
                    <label><input type="radio" name="q9" value="1"> 1</label>
                    <label><input type="radio" name="q9" value="2"> 2</label>
                    <label><input type="radio" name="q9" value="3"> 3</label>
                    <label><input type="radio" name="q9" value="4"> 4</label>
                    <label><input type="radio" name="q9" value="5"> 5</label>
                </div>
            </div>
            <div class="question">
                <label>Under the pastor's guidance, the church is moving toward greater health and outreach.</label>
                <div class="scale">
                    <label><input type="radio" name="q10" value="1"> 1</label>
                    <label><input type="radio" name="q10" value="2"> 2</label>
                    <label><input type="radio" name="q10" value="3"> 3</label>
                    <label><input type="radio" name="q10" value="4"> 4</label>
                    <label><input type="radio" name="q10" value="5"> 5</label>
                </div>
            </div>
            <div class="question">
                <label>Share an example of effective leadership from the pastor that has strengthened our session or congregation.</label>
                <textarea name="example2" placeholder="E.g., 'Leading the recent outreach planning with inclusivity.'"></textarea>
            </div>
            <div class="question">
                <label>Suggest one way the session could better support the pastor in leadership (e.g., shared tasks, training).</label>
                <textarea name="support2" placeholder="E.g., 'Monthly check-ins for burden-sharing.'"></textarea>
            </div>
            <div class="question">
                <label>In what area do you see God's grace most evident in the pastor's leading?</label>
                <textarea name="grace2" placeholder="E.g., 'In fostering unity amid challenges.'"></textarea>
            </div>
            <div class="question">
                <label>How can the session intercede for the pastor's leadership burdens this season?</label>
                <textarea name="prayer2" placeholder="E.g., 'Wisdom in decision-making.'"></textarea>
            </div>
        </div>

        <!-- Personal and Spiritual Life Section -->
        <div class="form-section">
            <h2>3. Personal and Spiritual Life</h2>
            <div class="question">
                <label>The pastor models a vibrant, dependent relationship with Christ (e.g., evident in prayer/devotion).</label>
                <div class="scale">
                    <label><input type="radio" name="q11" value="1"> 1</label>
                    <label><input type="radio" name="q11" value="2"> 2</label>
                    <label><input type="radio" name="q11" value="3"> 3</label>
                    <label><input type="radio" name="q11" value="4"> 4</label>
                    <label><input type="radio" name="q11" value="5"> 5</label>
                </div>
            </div>
            <div class="question">
                <label>The pastor exhibits humility, patience, and moral consistency in relationships.</label>
                <div class="scale">
                    <label><input type="radio" name="q12" value="1"> 1</label>
                    <label><input type="radio" name="q12" value="2"> 2</label>
                    <label><input type="radio" name="q12" value="3"> 3</label>
                    <label><input type="radio" name="q12" value="4"> 4</label>
                    <label><input type="radio" name="q12" value="5"> 5</label>
                </div>
            </div>
            <div class="question">
                <label>The pastor prioritizes family time and personal renewal to avoid burnout.</label>
                <div class="scale">
                    <label><input type="radio" name="q13" value="1"> 1</label>
                    <label><input type="radio" name="q13" value="2"> 2</label>
                    <label><input type="radio" name="q13" value="3"> 3</label>
                    <label><input type="radio" name="q13" value="4"> 4</label>
                    <label><input type="radio" name="q13" value="5"> 5</label>
                </div>
            </div>
            <div class="question">
                <label>The pastor builds trusting, encouraging bonds with elders, staff, and members.</label>
                <div class="scale">
                    <label><input type="radio" name="q14" value="1"> 1</label>
                    <label><input type="radio" name="q14" value="2"> 2</label>
                    <label><input type="radio" name="q14" value="3"> 3</label>
                    <label><input type="radio" name="q14" value="4"> 4</label>
                    <label><input type="radio" name="q14" value="5"> 5</label>
                </div>
            </div>
            <div class="question">
                <label>The pastor's life inspires others to pursue holiness and gospel-centered living.</label>
                <div class="scale">
                    <label><input type="radio" name="q15" value="1"> 1</label>
                    <label><input type="radio" name="q15" value="2"> 2</label>
                    <label><input type="radio" name="q15" value="3"> 3</label>
                    <label><input type="radio" name="q15" value="4"> 4</label>
                    <label><input type="radio" name="q15" value="5"> 5</label>
                </div>
            </div>
            <div class="question">
                <label>What Christ-like quality in the pastor's personal life has encouraged you recently?</label>
                <textarea name="quality3" placeholder="E.g., 'Genuine humility in admitting needs.'"></textarea>
            </div>
            <div class="question">
                <label>Offer one gentle suggestion for support in personal/spiritual rhythms (e.g., sabbath rest, accountability).</label>
                <textarea name="suggestion3" placeholder="E.g., 'Session-sponsored retreat time.'"></textarea>
            </div>
            <div class="question">
                <label>How does the pastor's example align with 1 Timothy 3:1-7 in ways we can affirm?</label>
                <textarea name="alignment3" placeholder="E.g., 'Above reproach in family leadership.'"></textarea>
            </div>
            <div class="question">
                <label>Name a specific need in the pastor's personal life for which you'll commit to prayer.</label>
                <textarea name="prayer3" placeholder="E.g., 'Renewed energy amid trials.'"></textarea>
            </div>
        </div>

        <button type="submit">Submit Assessment</button>
    </form>

    <script>
        function submitForm(event) {
            event.preventDefault();
            const formData = new FormData(document.getElementById('evaluationForm'));
            let results = 'Thank you! Your assessment has been submitted.\n\nQuick Summary of Ratings:\n';
            let totalScore = 0;
            let questionCount = 0;
            
            for (let [key, value] of formData.entries()) {
                if (key.startsWith('q') && value) {
                    const score = parseInt(value);
                    totalScore += score;
                    questionCount++;
                    results += `${key}: ${score}/5\n`;
                }
            }
            
            if (questionCount > 0) {
                const average = (totalScore / questionCount).toFixed(1);
                results += `\nOverall Average: ${average}/5\n\nYour comments will help foster growth—bless you!`;
            } else {
                results += '\nNo ratings provided—feel free to revisit.';
            }
            
            alert(results);
            // TODO: Replace alert with actual submission, e.g.:
            // fetch('https://formspree.io/f/your-endpoint', { method: 'POST', body: formData });
            // Or integrate with Google Apps Script for Sheets.
        }
    </script>
</body>
</html>
    
