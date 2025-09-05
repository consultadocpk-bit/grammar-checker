<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Grammar Checker - Free Online Tool</title>
    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }
        
        body {
            font-family: 'Segoe UI', -apple-system, BlinkMacSystemFont, Roboto, 'Helvetica Neue', sans-serif;
            line-height: 1.6;
            color: #333;
            background-color: #f8f9fa;
            padding: 20px;
        }
        
        .container {
            max-width: 1200px;
            margin: 0 auto;
        }
        
        header {
            text-align: center;
            margin-bottom: 30px;
            padding: 20px 0;
        }
        
        h1 {
            font-size: 2.5rem;
            color: #1a365d;
            margin-bottom: 10px;
            font-weight: 700;
        }
        
        .subtitle {
            font-size: 1.2rem;
            color: #4a5568;
            max-width: 700px;
            margin: 0 auto;
            font-weight: 400;
        }
        
        .grammar-tool {
            background-color: white;
            border-radius: 12px;
            box-shadow: 0 10px 25px -5px rgba(0, 0, 0, 0.1), 0 10px 10px -5px rgba(0, 0, 0, 0.04);
            overflow: hidden;
            margin-bottom: 30px;
        }
        
        .input-section {
            padding: 30px;
            border-bottom: 1px solid #e2e8f0;
        }
        
        .input-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 15px;
            flex-wrap: wrap;
            gap: 10px;
        }
        
        .input-title {
            font-size: 1.25rem;
            font-weight: 600;
            color: #2d3748;
        }
        
        .stats {
            display: flex;
            gap: 15px;
            font-size: 0.875rem;
            color: #718096;
        }
        
        textarea {
            width: 100%;
            height: 250px;
            padding: 18px;
            border: 1px solid #e2e8f0;
            border-radius: 8px;
            font-size: 16px;
            resize: vertical;
            margin-bottom: 20px;
            font-family: inherit;
            transition: border-color 0.2s;
        }
        
        textarea:focus {
            outline: none;
            border-color: #4299e1;
            box-shadow: 0 0 0 3px rgba(66, 153, 225, 0.2);
        }
        
        .button-container {
            display: flex;
            justify-content: center;
            gap: 15px;
            flex-wrap: wrap;
        }
        
        button {
            background: linear-gradient(to right, #2563eb, #1d4ed8);
            color: white;
            border: none;
            padding: 14px 28px;
            font-size: 16px;
            border-radius: 10px;
            cursor: pointer;
            transition: all 0.3s ease;
            display: flex;
            align-items: center;
            font-weight: 500;
            box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1), 0 2px 4px -1px rgba(0, 0, 0, 0.06);
        }
        
        button:hover {
            transform: translateY(-2px);
            box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1), 0 4px 6px -2px rgba(0, 0, 0, 0.05);
            background: linear-gradient(to right, #1d4ed8, #1e40af);
        }
        
        button:active {
            transform: translateY(0);
        }
        
        button i {
            margin-right: 10px;
        }
        
        button:disabled {
            background: #cbd5e0;
            cursor: not-allowed;
            transform: none;
            box-shadow: none;
        }
        
        .loading-spinner {
            animation: spin 1s linear infinite;
        }
        
        @keyframes spin {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }
        
        .results-section {
            padding: 30px;
            display: none;
        }
        
        .results-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 25px;
            flex-wrap: wrap;
            gap: 15px;
        }
        
        .results-title {
            font-size: 1.75rem;
            color: #2d3748;
            font-weight: 700;
        }
        
        .error-summary {
            display: flex;
            gap: 15px;
            flex-wrap: wrap;
        }
        
        .error-count {
            background: linear-gradient(to right, #e53e3e, #c53030);
            color: white;
            padding: 8px 16px;
            border-radius: 30px;
            font-weight: bold;
            display: flex;
            align-items: center;
            gap: 8px;
        }
        
        .category-counts {
            display: flex;
            gap: 10px;
            flex-wrap: wrap;
        }
        
        .category-pill {
            background-color: #edf2f7;
            color: #4a5568;
            padding: 5px 12px;
            border-radius: 20px;
            font-size: 0.875rem;
            display: flex;
            align-items: center;
            gap: 5px;
        }
        
        .grammar-category {
            background-color: #bee3f8;
            color: #2b6cb0;
        }
        
        .spelling-category {
            background-color: #fed7d7;
            color: #c53030;
        }
        
        .style-category {
            background-color: #e6fffa;
            color: #2c7a7b;
        }
        
        .punctuation-category {
            background-color: #ebf4ff;
            color: #3182ce;
        }
        
        .no-errors {
            text-align: center;
            padding: 40px 0;
            color: #38a169;
            border: 2px dashed #c6f6d5;
            border-radius: 10px;
            background-color: #f0fff4;
        }
        
        .no-errors i {
            font-size: 3.5rem;
            margin-bottom: 20px;
        }
        
        .no-errors h3 {
            font-size: 1.5rem;
            margin-bottom: 15px;
            color: #2f855a;
        }
        
        .error-item {
            background-color: white;
            border-radius: 10px;
            padding: 20px;
            margin-bottom: 20px;
            box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.05);
            border-left: 4px solid #e53e3e;
            transition: all 0.2s;
        }
        
        .error-item:hover {
            box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.08);
            transform: translateY(-2px);
        }
        
        .error-item.grammar {
            border-left-color: #2b6cb0;
        }
        
        .error-item.grammar:hover {
            border-left-color: #2c5282;
        }
        
        .error-item.spelling {
            border-left-color: #c53030;
        }
        
        .error-item.spelling:hover {
            border-left-color: #9b2c2c;
        }
        
        .error-item.style {
            border-left-color: #2c7a7b;
        }
        
        .error-item.style:hover {
            border-left-color: #285e61;
        }
        
        .error-item.punctuation {
            border-left-color: #3182ce;
        }
        
        .error-item.punctuation:hover {
            border-left-color: #2b6cb0;
        }
        
        .error-header {
            display: flex;
            justify-content: space-between;
            align-items: flex-start;
            margin-bottom: 15px;
            flex-wrap: wrap;
            gap: 10px;
        }
        
        .error-title {
            font-weight: 700;
            font-size: 1.1rem;
            color: #2d3748;
            display: flex;
            align-items: center;
            gap: 8px;
        }
        
        .error-category {
            background-color: #edf2f7;
            color: #4a5568;
            padding: 3px 10px;
            border-radius: 20px;
            font-size: 0.75rem;
            font-weight: 500;
        }
        
        .error-context {
            background-color: #f8fafc;
            border: 1px solid #e2e8f0;
            border-radius: 8px;
            padding: 15px;
            margin: 15px 0;
            position: relative;
            overflow: hidden;
        }
        
        .error-highlight {
            background-color: #fff3bf;
            padding: 2px 4px;
            border-radius: 3px;
            font-weight: 600;
            position: relative;
        }
        
        .error-highlight::after {
            content: '';
            position: absolute;
            bottom: 0;
            left: 0;
            width: 100%;
            height: 2px;
            background: repeating-linear-gradient(
                135deg,
                #eab308,
                #eab308 2px,
                transparent 2px,
                transparent 4px
            );
        }
        
        .error-message {
            color: #4a5568;
            line-height: 1.6;
            margin-bottom: 15px;
            padding-left: 5px;
            border-left: 3px solid #e2e8f0;
        }
        
        .rule-explanation {
            background-color: #f0f4f8;
            border-left: 3px solid #4299e1;
            padding: 15px;
            border-radius: 0 4px 4px 0;
            margin: 15px 0;
            font-size: 0.95rem;
        }
        
        .rule-title {
            font-weight: 600;
            color: #2b6cb0;
            margin-bottom: 5px;
            display: flex;
            align-items: center;
            gap: 5px;
        }
        
        .suggestions-section {
            display: flex;
            flex-direction: column;
            gap: 12px;
            margin-top: 15px;
        }
        
        .suggestion {
            display: flex;
            align-items: flex-start;
            gap: 10px;
            padding: 12px;
            background-color: #f8fafc;
            border-radius: 8px;
            border: 1px solid #e2e8f0;
        }
        
        .suggestion-icon {
            background-color: #48bb78;
            color: white;
            width: 24px;
            height: 24px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            flex-shrink: 0;
            margin-top: 3px;
        }
        
        .suggestion-content {
            flex: 1;
        }
        
        .suggestion-title {
            font-weight: 600;
            color: #2d3748;
            margin-bottom: 4px;
        }
        
        .suggestion-text {
            color: #4a5568;
            line-height: 1.5;
        }
        
        .corrected-example {
            background-color: #ebf8ff;
            border-left: 3px solid #3182ce;
            padding: 12px 15px;
            border-radius: 0 4px 4px 0;
            margin-top: 15px;
            font-family: 'Menlo', 'Monaco', 'Consolas', monospace;
        }
        
        .original-text {
            color: #c53030;
            text-decoration: line-through;
        }
        
        .corrected-text {
            color: #2f855a;
            font-weight: 500;
        }
        
        .api-status {
            display: flex;
            align-items: center;
            justify-content: center;
            margin: 25px 0;
            font-size: 0.95rem;
            color: #4a5568;
            gap: 8px;
        }
        
        .status-indicator {
            display: inline-block;
            width: 12px;
            height: 12px;
            border-radius: 50%;
            box-shadow: 0 0 0 3px rgba(72, 187, 120, 0.3);
        }
        
        .status-active {
            background-color: #48bb78;
        }
        
        .status-loading {
            background-color: #3182ce;
        }
        
        .status-error {
            background-color: #e53e3e;
        }
        
        .features-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 20px;
            margin-top: 40px;
        }
        
        .feature-card {
            background-color: white;
            border-radius: 10px;
            padding: 25px;
            box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.05);
            border: 1px solid #e2e8f0;
            transition: all 0.2s;
        }
        
        .feature-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.08);
            border-color: #e2e8f0;
        }
        
        .feature-icon {
            width: 50px;
            height: 50px;
            background: linear-gradient(135deg, #4299e1, #667eea);
            border-radius: 12px;
            display: flex;
            align-items: center;
            justify-content: center;
            margin-bottom: 15px;
            color: white;
            font-size: 1.2rem;
        }
        
        .feature-title {
            font-size: 1.25rem;
            font-weight: 600;
            color: #2d3748;
            margin-bottom: 10px;
        }
        
        .feature-description {
            color: #4a5568;
            line-height: 1.6;
        }
        
        footer {
            text-align: center;
            margin-top: 30px;
            color: #718096;
            font-size: 0.95rem;
            padding: 20px 0;
            border-top: 1px solid #e2e8f0;
        }
        
        .error-alert {
            background-color: #fff3bf;
            border-left: 4px solid #f1c40f;
            padding: 15px;
            margin: 20px 0;
            border-radius: 0 4px 4px 0;
        }
        
        .error-alert h3 {
            margin-bottom: 10px;
            color: #d35400;
        }
        
        .solution-steps {
            margin-top: 15px;
            padding-left: 20px;
        }
        
        .solution-steps li {
            margin-bottom: 8px;
        }
        
        .solution-steps i {
            color: #27ae60;
            margin-right: 8px;
        }
        
        @media (max-width: 768px) {
            .input-section, .results-section {
                padding: 20px;
            }
            
            h1 {
                font-size: 2rem;
            }
            
            .button-container {
                flex-direction: column;
            }
            
            button {
                width: 100%;
            }
        }
    </style>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
</head>
<body>
    <div class="container">
        <header>
            <h1>Grammar Checker</h1>
            <p class="subtitle">Write or paste your text in the box and click submit. The tool will show you the grammar mistakes in your text and provide explanations for each correction.</p>
        </header>
        
        <div id="api-error" class="error-alert" style="display: none;">
            <h3><i class="fas fa-exclamation-triangle"></i> API Connection Issue</h3>
            <p>Unable to connect to the grammar service. This usually happens when:</p>
            <ul class="solution-steps">
                <li><i class="fas fa-check-circle"></i> You're opening the file directly from your computer (file://)</li>
                <li><i class="fas fa-check-circle"></i> The free API is temporarily rate-limited</li>
                <li><i class="fas fa-check-circle"></i> Your browser is blocking cross-origin requests</li>
            </ul>
            <p><strong>Solutions:</strong></p>
            <ul class="solution-steps">
                <li><i class="fas fa-check-circle"></i> Upload this page to a web server or hosting service</li>
                <li><i class="fas fa-check-circle"></i> Try again in a few minutes if rate-limited</li>
                <li><i class="fas fa-check-circle"></i> Use the sample text button for a demonstration</li>
            </ul>
        </div>
        
        <div class="grammar-tool">
            <div class="input-section">
                <div class="input-header">
                    <h2 class="input-title">Enter Your Text</h2>
                    <div class="stats">
                        <span><i class="fas fa-font"></i> <span id="word-count">0</span> words</span>
                        <span><i class="fas fa-align-left"></i> <span id="char-count">0</span> characters</span>
                    </div>
                </div>
                <textarea id="text-input" placeholder="Write or paste your text here..."></textarea>
                <div class="button-container">
                    <button id="check-button">
                        <i class="fas fa-check-circle"></i> Check Grammar
                    </button>
                    <button id="sample-button" style="background: linear-gradient(to right, #4a5568, #718096);">
                        <i class="fas fa-flask"></i> Try Sample Text
                    </button>
                    <button id="clear-button" style="background: linear-gradient(to right, #718096, #a0aec0); color: #2d3748;">
                        <i class="fas fa-trash-alt"></i> Clear Text
                    </button>
                </div>
            </div>
            
            <div class="results-section" id="results-section">
                <div class="results-header">
                    <h2 class="results-title">Grammar Analysis Results</h2>
                    <div class="error-summary">
                        <span class="error-count" id="error-count">
                            <i class="fas fa-exclamation-triangle"></i> <span id="total-errors">0</span> Issues
                        </span>
                        <div class="category-counts" id="category-counts">
                            <!-- Category pills will be added here -->
                        </div>
                    </div>
                </div>
                <div id="results-container">
                    <!-- Results will be displayed here -->
                </div>
            </div>
        </div>
        
        <div class="api-status">
            <span class="status-indicator status-active" id="status-indicator"></span>
            <span id="status-text">Using free LanguageTool API • No registration required</span>
        </div>
        
        <div class="features-grid">
            <div class="feature-card">
                <div class="feature-icon">
                    <i class="fas fa-shield-alt"></i>
                </div>
                <h3 class="feature-title">Privacy First</h3>
                <p class="feature-description">Your text is sent securely to LanguageTool's API for analysis. No data is stored on our servers.</p>
            </div>
            <div class="feature-card">
                <div class="feature-icon">
                    <i class="fas fa-graduation-cap"></i>
                </div>
                <h3 class="feature-title">Learn as You Write</h3>
                <p class="feature-description">Get detailed explanations for each error to improve your writing skills over time. Not just corrections - understanding.</p>
            </div>
            <div class="feature-card">
                <div class="feature-icon">
                    <i class="fas fa-plug"></i>
                </div>
                <h3 class="feature-title">No Setup Required</h3>
                <p class="feature-description">Works with the free LanguageTool API. Just open the page and start writing - no installation needed.</p>
            </div>
        </div>
        
        <footer>
            <p>© 2023 Grammar Checker • Powered by LanguageTool API</p>
        </footer>
    </div>

    <script>
        document.addEventListener('DOMContentLoaded', function() {
            const textInput = document.getElementById('text-input');
            const checkButton = document.getElementById('check-button');
            const sampleButton = document.getElementById('sample-button');
            const clearButton = document.getElementById('clear-button');
            const resultsSection = document.getElementById('results-section');
            const resultsContainer = document.getElementById('results-container');
            const errorCount = document.getElementById('error-count');
            const totalErrors = document.getElementById('total-errors');
            const categoryCounts = document.getElementById('category-counts');
            const wordCountEl = document.getElementById('word-count');
            const charCountEl = document.getElementById('char-count');
            const statusIndicator = document.getElementById('status-indicator');
            const statusText = document.getElementById('status-text');
            const apiError = document.getElementById('api-error');
            
            // Sample texts for demonstration
            const sampleTexts = [
                "Their going to the store to get some stuff. Its going to be really fun and everyone will have a good time. The project was very good and everyone was really happy with the results.",
                "Me and him went to see the movie. I could of went with you if I had known. This is a very important matter that needs to be address.",
                "The data shows that their is a significant correlation between the two variables. The results was very surprising and unexpected. We need to analyze this further."
            ];
            
            // Initialize
            updateWordCount();
            
            // Event listeners
            textInput.addEventListener('input', updateWordCount);
            checkButton.addEventListener('click', analyzeText);
            sampleButton.addEventListener('click', loadSampleText);
            clearButton.addEventListener('click', clearText);
            
            // Load saved text from localStorage
            if (localStorage.getItem('grammarText')) {
                textInput.value = localStorage.getItem('grammarText');
                updateWordCount();
            }
            
            // Update word count
            function updateWordCount() {
                const text = textInput.value;
                const words = text.trim() ? text.trim().split(/\s+/).length : 0;
                const chars = text.length;
                
                wordCountEl.textContent = words;
                charCountEl.textContent = chars;
                localStorage.setItem('grammarText', text);
            }
            
            // Load sample text
            function loadSampleText() {
                const randomIndex = Math.floor(Math.random() * sampleTexts.length);
                textInput.value = sampleTexts[randomIndex];
                updateWordCount();
                analyzeText();
            }
            
            // Clear text
            function clearText() {
                textInput.value = '';
                updateWordCount();
                resultsSection.style.display = 'none';
                apiError.style.display = 'none';
                statusIndicator.className = 'status-indicator status-active';
                statusText.textContent = 'Using free LanguageTool API • No registration required';
            }
            
            // Analyze text with LanguageTool API
            async function analyzeText() {
                const text = textInput.value.trim();
                
                if (!text) {
                    alert('Please enter some text to check');
                    return;
                }
                
                // Show loading state
                checkButton.disabled = true;
                const originalText = checkButton.innerHTML;
                checkButton.innerHTML = '<i class="fas fa-spinner fa-spin"></i> Checking Grammar...';
                apiError.style.display = 'none';
                
                try {
                    // Call LanguageTool API directly
                    const response = await fetch('https://api.languagetool.org/v2/check', {
                        method: 'POST',
                        headers: {
                            'Content-Type': 'application/x-www-form-urlencoded',
                        },
                        body: `text=${encodeURIComponent(text)}&language=en-US`
                    });
                    
                    if (!response.ok) {
                        throw new Error(`API request failed with status ${response.status}`);
                    }
                    
                    const data = await response.json();
                    displayResults(data, text);
                    resultsSection.style.display = 'block';
                    
                    // Update status
                    statusIndicator.className = 'status-indicator status-active';
                    statusText.textContent = 'Analysis completed successfully';
                } catch (error) {
                    console.error('Grammar analysis error:', error);
                    showError(error);
                } finally {
                    // Reset button
                    checkButton.disabled = false;
                    checkButton.innerHTML = originalText;
                }
            }
            
            // Show error message
            function showError(error) {
                apiError.style.display = 'block';
                statusIndicator.className = 'status-indicator status-error';
                
                // Check if it's a CORS error (common when opening HTML file directly)
                if (error.message.includes('CORS') || error.message.includes('NetworkError')) {
                    statusText.innerHTML = 'API connection issue • <strong>Open this page via web server</strong>';
                } else if (error.message.includes('429')) {
                    statusText.innerHTML = 'API connection issue • <strong>Rate limit exceeded</strong> (try again in 1 minute)';
                } else {
                    statusText.innerHTML = 'API connection issue • <strong>Check your internet connection</strong>';
                }
            }
            
            // Display results
            function displayResults(data, originalText) {
                if (!data.matches || data.matches.length === 0) {
                    resultsContainer.innerHTML = `
                        <div class="no-errors">
                            <i class="fas fa-check-circle"></i>
                            <h3>No grammar issues found!</h3>
                            <p>Your text appears to be grammatically correct. Great job!</p>
                        </div>
                    `;
                    
                    // Update counts
                    totalErrors.textContent = '0';
                    categoryCounts.innerHTML = `
                        <span class="category-pill grammar-category">
                            <i class="fas fa-check"></i> 0 Grammar
                        </span>
                        <span class="category-pill spelling-category">
                            <i class="fas fa-check"></i> 0 Spelling
                        </span>
                        <span class="category-pill style-category">
                            <i class="fas fa-check"></i> 0 Style
                        </span>
                    `;
                    return;
                }
                
                // Count errors by category
                const categoryCountsObj = {
                    grammar: 0,
                    spelling: 0,
                    style: 0,
                    punctuation: 0
                };
                
                // Process each match to categorize
                data.matches.forEach(match => {
                    const ruleId = match.ruleId.toUpperCase();
                    
                    if (ruleId.includes('SPELLING') || ruleId.includes('TYPOS')) {
                        categoryCountsObj.spelling++;
                    } else if (ruleId.includes('PUNCTUATION') || ruleId.includes('COMMA') || 
                              ruleId.includes('PERIOD') || ruleId.includes('EXCLAMATION')) {
                        categoryCountsObj.punctuation++;
                    } else if (ruleId.includes('STYLE') || ruleId.includes('REDUNDANCY') || 
                              ruleId.includes('FORMAL') || ruleId.includes('COLLOQUIALISM')) {
                        categoryCountsObj.style++;
                    } else {
                        categoryCountsObj.grammar++;
                    }
                });
                
                // Update UI counters
                const total = data.matches.length;
                totalErrors.textContent = total;
                
                categoryCounts.innerHTML = `
                    ${categoryCountsObj.grammar > 0 ? 
                        `<span class="category-pill grammar-category">
                            <i class="fas fa-book"></i> ${categoryCountsObj.grammar} Grammar
                        </span>` : ''}
                    ${categoryCountsObj.spelling > 0 ? 
                        `<span class="category-pill spelling-category">
                            <i class="fas fa-spell-check"></i> ${categoryCountsObj.spelling} Spelling
                        </span>` : ''}
                    ${categoryCountsObj.style > 0 ? 
                        `<span class="category-pill style-category">
                            <i class="fas fa-pen-fancy"></i> ${categoryCountsObj.style} Style
                        </span>` : ''}
                    ${categoryCountsObj.punctuation > 0 ? 
                        `<span class="category-pill punctuation-category">
                            <i class="fas fa-exclamation"></i> ${categoryCountsObj.punctuation} Punctuation
                        </span>` : ''}
                `;
                
                // Generate results HTML
                let resultsHTML = '';
                
                data.matches.forEach(match => {
                    // Determine category for styling
                    let category = 'grammar';
                    const ruleId = match.ruleId.toUpperCase();
                    
                    if (ruleId.includes('SPELLING') || ruleId.includes('TYPOS')) {
                        category = 'spelling';
                    } else if (ruleId.includes('PUNCTUATION') || ruleId.includes('COMMA') || 
                              ruleId.includes('PERIOD') || ruleId.includes('EXCLAMATION')) {
                        category = 'punctuation';
                    } else if (ruleId.includes('STYLE') || ruleId.includes('REDUNDANCY') || 
                              ruleId.includes('FORMAL') || ruleId.includes('COLLOQUIALISM')) {
                        category = 'style';
                    }
                    
                    // Extract context with error highlighted
                    const errorStart = match.context.offset;
                    const errorLength = match.length;
                    const errorText = originalText.substring(errorStart, errorStart + errorLength);
                    
                    // Create context display with error highlighted
                    const beforeContext = match.context.text.substring(0, match.offset - match.context.offset);
                    const errorContext = match.context.text.substring(
                        match.offset - match.context.offset, 
                        match.offset - match.context.offset + match.length
                    );
                    const afterContext = match.context.text.substring(
                        match.offset - match.context.offset + match.length
                    );
                    
                    // Get rule explanation
                    const ruleExplanation = getRuleExplanation(match.ruleId, errorText, match.message);
                    
                    // Build suggestions
                    let suggestionsHTML = '';
                    if (match.replacements && match.replacements.length > 0) {
                        suggestionsHTML = '<div class="suggestions-section">';
                        
                        // Show up to 3 suggestions
                        const maxSuggestions = Math.min(3, match.replacements.length);
                        for (let i = 0; i < maxSuggestions; i++) {
                            const replacement = match.replacements[i];
                            suggestionsHTML += `
                                <div class="suggestion">
                                    <div class="suggestion-icon">
                                        <i class="fas fa-check"></i>
                                    </div>
                                    <div class="suggestion-content">
                                        <div class="suggestion-title">Suggestion #${i + 1}</div>
                                        <div class="suggestion-text">
                                            Replace <strong>"${errorText}"</strong> with <strong>"${replacement.value}"</strong>
                                        </div>
                                    </div>
                                </div>
                            `;
                        }
                        
                        // Add corrected example
                        const correctedText = originalText.substring(0, errorStart) + 
                                            match.replacements[0].value + 
                                            originalText.substring(errorStart + errorLength);
                        
                        const contextStart = Math.max(0, errorStart - 20);
                        const contextEnd = Math.min(originalText.length, errorStart + errorLength + 20);
                        const contextBefore = originalText.substring(contextStart, errorStart);
                        const contextAfter = originalText.substring(errorStart + errorLength, contextEnd);
                        
                        const correctedContext = contextBefore + 
                                               match.replacements[0].value + 
                                               contextAfter;
                        
                        suggestionsHTML += `
                            <div class="corrected-example">
                                <span class="original-text">${contextBefore}<strong>${errorText}</strong>${contextAfter}</span>
                                <br>
                                <span class="corrected-text">${correctedContext}</span>
                            </div>
                        `;
                        
                        suggestionsHTML += '</div>';
                    }
                    
                    resultsHTML += `
                        <div class="error-item ${category}">
                            <div class="error-header">
                                <h3 class="error-title">
                                    <i class="fas fa-exclamation-circle"></i> ${match.message}
                                </h3>
                                <span class="error-category">${category.charAt(0).toUpperCase() + category.slice(1)}</span>
                            </div>
                            
                            <div class="error-context">
                                ${beforeContext}<span class="error-highlight">${errorContext}</span>${afterContext}
                            </div>
                            
                            <div class="error-message">
                                ${match.shortMessage ? match.shortMessage + '. ' : ''}
                                This appears to be an issue with <strong>${category}</strong>.
                            </div>
                            
                            ${ruleExplanation ? `
                            <div class="rule-explanation">
                                <div class="rule-title">
                                    <i class="fas fa-graduation-cap"></i> Grammar Rule Explanation
                                </div>
                                ${ruleExplanation}
                            </div>
                            ` : ''}
                            
                            ${suggestionsHTML}
                        </div>
                    `;
                });
                
                resultsContainer.innerHTML = resultsHTML;
            }
            
            // Get detailed rule explanation
            function getRuleExplanation(ruleId, errorText, fullMessage) {
                const ruleIdUpper = ruleId.toUpperCase();
                const lowerError = errorText.toLowerCase();
                const lowerMessage = fullMessage.toLowerCase();
                
                // Common grammar rules
                if (ruleIdUpper.includes('UPPERCASE_SENTENCE_START')) {
                    return 'In English, every sentence should begin with a capital letter. This helps readers identify the beginning of new thoughts and improves readability.';
                }
                
                if (ruleIdUpper.includes('EN_A_VS_AN')) {
                    return 'The choice between "a" and "an" depends on the sound that follows, not the actual letter. Use "an" before words that begin with vowel sounds (a, e, i, o, u), and "a" before words that begin with consonant sounds.';
                }
                
                if (ruleIdUpper.includes('COMMA_COMPOUND') || ruleIdUpper.includes('RUN_ON_SENTENCE')) {
                    return 'When joining two independent clauses (complete sentences) with a conjunction like "and," "but," or "or," you need a comma before the conjunction. Without the comma, it creates a run-on sentence that can be confusing to readers.';
                }
                
                if (ruleIdUpper.includes('DOUBLE_PUNCTUATION')) {
                    return 'Using two punctuation marks together (like a period followed by a comma) is incorrect in standard English. Choose the appropriate punctuation mark for the sentence structure.';
                }
                
                if (ruleIdUpper.includes('EN THERE_VS THEIR')) {
                    return 'This is a common homophone confusion. "Their" shows possession (belonging to them), while "there" refers to a place. "They\'re" is a contraction of "they are."';
                }
                
                if (ruleIdUpper.includes('EN_YOUR_VS_YOU_RE')) {
                    return '"Your" shows possession (belonging to you), while "you\'re" is a contraction of "you are." Always use the apostrophe in contractions to indicate missing letters.';
                }
                
                if (ruleIdUpper.includes('EN_IT_S_VS_ITS')) {
                    return '"It\'s" is always a contraction of "it is" or "it has." "Its" shows possession (belonging to it). Unlike other possessive pronouns (his, hers, yours), "its" does not use an apostrophe.';
                }
                
                if (ruleIdUpper.includes('REDUNDANCY')) {
                    return 'This phrase contains redundant words that repeat the same meaning. Removing unnecessary words makes your writing more concise and impactful.';
                }
                
                if (ruleIdUpper.includes('PASSIVE_VOICE')) {
                    return 'Passive voice constructions (e.g., "was done") can make writing less direct and engaging. Active voice (e.g., "we did") is generally preferred for clarity and impact in most writing contexts.';
                }
                
                if (ruleIdUpper.includes('MORFOLOGIK_RULE_EN_US') || ruleIdUpper.includes('SPELLING')) {
                    return 'This appears to be a spelling error. English spelling can be challenging due to its complex history and multiple language influences. Double-check the correct spelling of this word.';
                }
                
                // Check for specific words
                if (lowerError === 'their' || lowerError === 'there' || lowerError === "they're") {
                    return 'This is a common homophone confusion. "Their" shows possession (belonging to them), "there" refers to a place, and "they\'re" is a contraction of "they are."';
                }
                
                if (lowerError === 'your' || lowerError === "you're") {
                    return '"Your" shows possession (belonging to you), while "you\'re" is a contraction of "you are." Always use the apostrophe in contractions to indicate missing letters.';
                }
                
                if (lowerError === 'its' || lowerError === "it's") {
                    return '"It\'s" is always a contraction of "it is" or "it has." "Its" shows possession (belonging to it). Unlike other possessive pronouns (his, hers, yours), "its" does not use an apostrophe.';
                }
                
                if (lowerError === 'very' || lowerError === 'really' || lowerError === 'quite') {
                    return 'Consider using more precise language. Words like "very," "really," and "quite" are often unnecessary intensifiers that weaken your writing. Replace them with stronger, more specific vocabulary.';
                }
                
                // Check message content
                if (lowerMessage.includes('capitalization')) {
                    return 'English sentences must begin with a capital letter. This is a fundamental rule of English writing that helps readers identify the start of new sentences.';
                }
                
                if (lowerMessage.includes('punctuation')) {
                    return 'Proper punctuation is essential for clear communication. It helps readers understand the structure of your sentences and the relationships between ideas.';
                }
                
                if (lowerMessage.includes('spelling')) {
                    return 'Correct spelling is important for credibility and clarity. Misspelled words can confuse readers and undermine your message.';
                }
                
                // Default explanation
                return 'This is a common writing issue that affects clarity or correctness. Review the suggestion to improve your text.';
            }
        });
    </script>
</body>
</html>
