<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Exam Fun Facts</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 20px;
        }

        .container {
            background: white;
            border-radius: 20px;
            box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
            padding: 60px 40px;
            max-width: 600px;
            text-align: center;
            animation: slideIn 0.6s ease-out;
        }

        @keyframes slideIn {
            from {
                opacity: 0;
                transform: translateY(-30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        h1 {
            color: #667eea;
            margin-bottom: 40px;
            font-size: 2.5em;
            text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.1);
        }

        .fact-box {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 40px;
            border-radius: 15px;
            margin-bottom: 40px;
            min-height: 150px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.3em;
            line-height: 1.6;
            font-weight: 500;
            animation: fadeIn 0.8s ease-in;
            box-shadow: 0 10px 25px rgba(102, 126, 234, 0.4);
        }

        @keyframes fadeIn {
            from {
                opacity: 0;
            }
            to {
                opacity: 1;
            }
        }

        button {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            border: none;
            padding: 15px 40px;
            font-size: 1.1em;
            border-radius: 50px;
            cursor: pointer;
            transition: all 0.3s ease;
            box-shadow: 0 5px 15px rgba(102, 126, 234, 0.4);
            font-weight: 600;
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        button:hover {
            transform: translateY(-3px);
            box-shadow: 0 8px 20px rgba(102, 126, 234, 0.6);
        }

        button:active {
            transform: translateY(-1px);
        }

        .emoji {
            font-size: 3em;
            margin-bottom: 20px;
        }

        .footer {
            margin-top: 40px;
            color: #999;
            font-size: 0.9em;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>🎓 Exam Fun Facts</h1>
        <div class="emoji" id="emoji">🌟</div>
        <div class="fact-box" id="factBox">
            Click the button below to discover a fun fact about passing exams!
        </div>
        <button onclick="generateFact()">Get Random Fun Fact</button>
        <div class="footer">
            <p>Click the button to reveal amazing facts about exam success! 🚀</p>
        </div>
    </div>

    <script>
        const facts = [
            { text: "Studies show that students who take breaks during exam prep have 25% better retention rates than those who cram continuously!", emoji: "🧠" },
            { text: "The smell of rosemary can improve memory and concentration during exams. Some students even carry it in their pockets!", emoji: "🌿" },
            { text: "Getting 7-9 hours of sleep before an exam can improve your performance by up to 40%!", emoji: "😴" },
            { text: "Chewing gum during an exam can boost focus and reduce anxiety, but remember—no chewing in the actual exam room!", emoji: "🎯" },
            { text: "Moving around and light exercise before an exam increases blood flow to the brain and improves cognitive function!", emoji: "🏃" },
            { text: "Writing down your worries before an exam can reduce test anxiety by up to 30%!", emoji: "📝" },
            { text: "The color blue is known to enhance calm and focus. Studies show it helps during high-pressure situations like exams!", emoji: "💙" },
            { text: "Cold water splash on your face 10 minutes before an exam can increase alertness and mental clarity!", emoji: "💧" },
            { text: "Students who smile while studying actually perform better on exams—happiness improves memory encoding!", emoji: "😊" },
            { text: "Visualizing success before an exam actually works! Your brain can't tell the difference between real and vividly imagined practice.", emoji: "✨" },
            { text: "Teaching the material to someone else before an exam increases your understanding by 90% compared to just reading!", emoji: "👥" },
            { text: "Taking practice exams is 8 times more effective than just re-reading notes!", emoji: "📊" },
            { text: "Your brain releases dopamine when you accomplish goals—passing an exam gives you a natural high!", emoji: "🎉" },
            { text: "The human brain learns better in the morning! If possible, schedule important exams for morning sessions.", emoji: "🌅" },
            { text: "Positive self-talk can increase exam performance by up to 20%. Tell yourself 'I can do this!' and mean it!", emoji: "💪" },
            { text: "Eating a banana before an exam is great—potassium helps maintain focus and reduces stress!", emoji: "🍌" },
            { text: "Students who organize their study material in visual maps pass exams 34% more often than those who use lists!", emoji: "🗺️" },
            { text: "Taking 5-minute power naps while studying can boost memory retention without making you feel groggy!", emoji: "⚡" },
            { text: "Music with a 60-beat tempo can synchronize your brain waves and enhance concentration during exam prep!", emoji: "🎵" },
            { text: "Passing an exam activates the reward centers in your brain—celebrate every success, no matter how small!", emoji: "🏆" }
        ];

        function generateFact() {
            const randomIndex = Math.floor(Math.random() * facts.length);
            const randomFact = facts[randomIndex];
            
            document.getElementById('emoji').textContent = randomFact.emoji;
            document.getElementById('factBox').textContent = randomFact.text;
            
            // Add animation
            document.getElementById('factBox').style.animation = 'none';
            setTimeout(() => {
                document.getElementById('factBox').style.animation = 'fadeIn 0.8s ease-in';
            }, 10);
        }

        // Generate a fact on page load
        window.addEventListener('load', generateFact);
    </script>
</body>
</html>
