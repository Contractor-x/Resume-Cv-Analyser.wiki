
# <h1> Home · Resume-CV-Analyser Wiki</h1>

<blockquote>
<p> Built by <a href="https://github.com/Siddiha"><strong>Siddiha</strong></a> for the <strong>Perplexity API Hackathon</strong><br>
</blockquote>

<hr>
<h2> Overview</h2>
<p><strong>Resume-CV-Analyser</strong> is an intelligent resume analysis platform tailored for job seekers, recruiters, and career coaches. It empowers users with AI-back<hr>

<h2> Features</h2>
<ul>
<li>
<p>Upload PDF or paste resume text</p>
</li>
<li>
<p>Paste job description for real-time comparison</p>
</li>
<li>
<p>Uses <strong>Perplexity Sonar API</strong> to extract semantic relevance</p>
</li>
<li>
<p>Reports:</p>
<ul>
<li>
<p>Keyword matches</p>
</li>
<li>
<p>Missing skills</p>
</li>
<li>
<p>Skills alignment score (0–10)</p>
</li>
<li>
<p>Personalized suggestions</p>
</li>
<li>
<p>ATS readiness tips</p>
</li>
</ul>
</li>
<li>
<p>Download full resume analysis report</p>
</li>
<li>
<p>Fast, clean UI powered by <strong>Streamlit</strong></p>
</li>
</ul>
<hr>
<h2>Live Flow Diagram</h2>
<pre><code class="language-mermaid">graph TD
    A[Upload Resume or Paste Text] --&gt; B[Enter Job Description]
    B --&gt; C[Run Perplexity Sonar API]
    C --&gt; D[Get Analysis Report]
    D --&gt; E[Download or Improve Resume]
</code></pre>
<hr>
<h2>🛠 Tech Stack</h2>

Tool | Purpose
-- | --
Python | Core backend logic
Streamlit | Frontend/UI
PyPDF2 | PDF text extraction
python-dotenv | Manage env vars
Perplexity Sonar API | NLP & insights engine


<hr>
<h2>📁 Project Structure</h2>
<pre><code class="language-plaintext">Resume-CV-Analyser/
├── venv/                  # Python virtual environment
├── app.py                 # Main Streamlit app
├── key.env                # API key file
├── requirements.txt       # Dependencies
└── README.md              # Project documentation
</code></pre>
<hr>
<h2> Getting Started</h2>
<h3>1. Clone the Repository</h3>
<pre><code class="language-bash">git clone https://github.com/Siddiha/Resume-CV-Analyser.git
cd Resume-CV-Analyser
</code></pre>
<h3>2. Create and Activate Virtual Environment</h3>
<pre><code class="language-bash">python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
</code></pre>
<h3>3. Install Dependencies</h3>
<pre><code class="language-bash">pip install -r requirements.txt
</code></pre>
<h3>4. Add API Key</h3>
<p>Create a <code>.env</code> or <code>key.env</code> file:</p>
<pre><code class="language-env">PERPLEXITY_API_KEY=your_perplexity_api_key_here
</code></pre>
<p>Alternatively, enter it manually in the Streamlit UI.</p>
<h3>5. Launch the App</h3>
<pre><code class="language-bash">streamlit run app.py
</code></pre>
<hr>
<h2> How to Use</h2>
<ol>
<li>
<p>Enter your Perplexity API key when prompted</p>
</li>
<li>
<p>Paste your job description</p>
</li>
<li>
<p>Upload your resume (PDF or raw text)</p>
</li>
<li>
<p>Click <strong>Analyze Resume</strong></p>
</li>
<li>
<p>Review insights &amp; download results</p>
</li>
</ol>
<hr>
<h2> What You'll See in the Report</h2>
<ul>
<li>
<p> Keyword Match Analysis</p>
</li>
<li>
<p> Skills Gap &amp; Recommendations</p>
</li>
<li>
<p> Skills Fit Score (out of 10)</p>
</li>
<li>
<p> Relevance of Experience</p>
</li>
<li>
<p> Resume Improvement Tips</p>
</li>
<li>
<p> ATS Optimization Checklist</p>
</li>
</ul>
<hr>
<h2> API Usage</h2>
<p>This tool connects to <a href="https://www.perplexity.ai/api">Perplexity API</a>.<br>
A valid key is required and should be stored securely in your environment file or entered in-app.</p>
<hr>
<h2> Ideal Users</h2>
<ul>
<li>
<p> Job Seekers</p>
</li>
<li>
<p> Career Coaches</p>
</li>
<li>
<p> Recruiters</p>
</li>
<li>
<p> Resume Writers</p>
</li>
</ul>
<hr>
<h2> Requirements</h2>
<pre><code class="language-txt">streamlit
python-dotenv
requests
PyPDF2
</code></pre>
<p>Install everything:</p>
<pre><code class="language-bash">pip install -r requirements.txt
</code></pre>
<hr>
<h2>License</h2>
<p>Licensed under the <a href="https://opensource.org/licenses/MIT">MIT License</a></p>
<hr>
<h3>❤️ Built by <a href="https://github.com/Siddiha"><strong>Siddiha</strong></a></h3>

