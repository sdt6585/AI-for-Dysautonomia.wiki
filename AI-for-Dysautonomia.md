> I'm sharing this both to share what I've learned and to get feedback from others.  Feel free to chime in with what's been useful to you, where I might be going wrong, crazy hallucinations that I've missed in the documents that AI generated, etc.

I've been trying to use AI (Chat GPT primarily with some Claude, mostly because Deepseek is overloaded often and Gemini tells me to go see a doctor too frequently and just annoys me personally).

I use it for four main things:
- **Real time Life Coach:**
	- Daily task management/execution (especially when executive function starts failing)
	- Medication management and symptom tracking
	- Communication coaching
- **Nutrition/fluid tracking**
- **Medical Planning/Understanding:**
	- Understanding diagnostic testing/advice from doctors
	- Also deciding what kinds of doctor's appointments/testing/treatment to seek out
	- And writing messages that fit in those annoying 500-1000 character physician messaging tools!
- **Deep Research**
	- Understanding research papers
	- Generating a meta-analysis at a level I can understand specific to my symptoms across domains
	- Synthesizing this into flow charts so I can understand/remember it (using mermaid diagrams)

>I've started using obsidian as a note taking app mostly because it simplifies talking to AI since AI can very easily generate markdown that copies over directly as well as mermaid diagrams that can be embedded in obsidian very easily.

### Real Time Life Coach
> This has been incredibly useful when my memory and cognition decline to help me choose what to do, remember what I planned to do, and choose strategic rest when things start to decline.
- I setup a project that describes the kind of life coach I want, my personality, communication/social goals, my approach to task management, and psychological thinkers I want it to draw upon in it's responses.
  - [Example Instructions](https://github.com/sdt6585/AI-for-Dysautonomia/wiki/Life-Coach-%E2%80%90-Example-Project-Instructions)
- I talk to it all day, but specifically:
	- Symptom Tracking/Logging:
		- Log Morning/Evening vitals (laying/standing BP/HR on waking, BP on laying down and 10 minutes later at night)
		- Log when I take medications, get feedback when I need to think through any extra doses or changes through the day and log those
		- Verbally explain cognitive/memory issues, syncope/pre-syncope occurrences, pain, allergic immune/autoimmune dysregulation, and other symptoms as they happen
		- Generate a morning and evening symptom log entry that I copy into markdown/obsidian each night to use later when I forget everything when I go to the doctor
	- Task management
		- Plan my week once per week with planned appointments and goals for the week if I can, copy it into a chat that I keep up all week
		- Plan my day each morning and copy/paste it into a chat so it knows my plan for the day and can help me adjust as life happens or stay on track as memory fails
		- I check in periodically throughout the day to let it know where I'm at or get back on track if things adjust.
	- Communication coaching
		- Communication/interactions can seem overwhelming when hyperadrenergic - I often paste texts/emails from people into the chat both to explain my level of reaction as a symptom and get help formulating a response that is appropriate to the relationship.

### Nutrition/Fluid Tracking
> This has been easier for me than using an app - just using speech to text to describe what I eat/drink is easier than logging it all perfectly in an app though it has some challenges in that it can be very wrong sometimes.  I find the ease of use worth the frustration of hallucinations but this may not be fore everyone.
- I setup a project that describes my nutrition goals (min. and goal protein/sat fat, target calorie range, target fluid intake, target sodium/potassium goals).  I tell it how I want data formatted, and some key nutrition facts for things it gets wrong often.  I also told it that my goal is to fuel my body not to meet my nutrition or weight goals perfectly and to help remind me of that and some tips for when I want to binge eat when hyperadrenergic (ie, eat something healthy and filling, chug water, and go for a 5 min walk before ordering a pizza)
   - [Example Project Instructions](https://github.com/sdt6585/AI-for-Dysautonomia/wiki/Nutrition-Coach-%E2%80%90-Example-Project-Instructions)
- I dictate using voice to text when I have a drink/eat something.
	- Side note - this has somehow helped me get more consistent about making 2 L of electrolyte water every morning and taking it with me since I feel like I achieved something when I log it all early in the day and then feel like I have to drink it so that I'm honest....with the computer.  It's weird but it works for me.

### Medical Planning/Questions/Treatment Strategy:
>This has helped me be a better patient, become more comfortable advocating for myself, and helped me learn the right terminology to use when interacting with doctors.  It's also just been a good tool when I have a stray thought or medical fear to say - "How do I know I don't have an adrenal medulla tumor" and have that fear validated, checked against my lab tests and get potential path to  knowing the answer to that rather than just worrying about it every time my brain is racing because I'm full of norepinephrine post syncope.
- I setup a project that tells chat gpt that it is being evaluated as a tool to help doctors and validate their diagnoses , to provide a differential diagnosis based on presented information, and order those by likelihood with a percentage for likelihood.  Additionally, I tell it that it might just be used for patient education and upload my lab test results and symptom tracking information as project files.
   - [Example Project Instructions](https://github.com/sdt6585/AI-for-Dysautonomia/wiki/Medical-Advisor-%E2%80%90-Example-Project-Instructions)
- I ask questions like the following:
	- I felt this way today/over the past week (describe symptoms)- what do you think is going on? What can I do about it?
	- The doctor told me to do XXXX, is that the best treatment or are there better alternatives? Rank the potential treatments by magnitude of effect on my symptoms.
	- I was prescribed XXXXX medicine, does it fit my symptoms or are there alternative approaches that make more sense.
	- Teach me about XXXXX symptom in POTS, explain it at a level that (describe the level you want it described at - 5 year old, person that failed college biology 10 years ago, intelligent but impaired cognition/memory) could understand but also introduce technical language that will help me communicate with doctor's in their language.
	- I don't think XXXXX medication/exercise/environmental change/workplace accommodation/etc is working - help me plan how to communicate this to my doctor/partner/boss/friend and brainstorm alternative options.
	- I have an appointment with XXXXX doctor coming up. Help me prepare for it to communicate how I've been feeling, what my most important symptoms are, and my goals for the visit - upload or paste your symptom log for the past few weeks from the above life coach / symptom log above for reference.  (this has been incredibly helpful to print and take to appointments)

### Deep Research
> This has been a recent addition to Chat GPT and I've finally grasped how to use it effectively for me after failing to use it Succesfully in notebook LM/gemini in the past (because I was approaching it wrong).  It's been incredibly useful to expand my medical knowledge, understand they why behind tests, prioritize what kind of doctors/testing/treatment are appropriate to my symptoms and in line with current best practices.
- Some examples of what I've generated with this process:
	- [POTS](https://github.com/sdt6585/AI-for-Dysautonomia/wiki/POTS-Research)
	- [MCAS](https://github.com/sdt6585/AI-for-Dysautonomia/wiki/MCAS-Research)
	- [ME/CFS](https://github.com/sdt6585/AI-for-Dysautonomia/wiki/ME-CFS-Research)
- I use the Audify browser to listen to these like audio books (it's a little rough with all the citations but doable when I can't read all of it).  I either export the PDF from obsidian and send it to myself using one drive/google drive/dropbox/apple cloud or upload to a github repository.  This generates very long documents sometimes.  I think the POTS document is 50-60 pages as a pdf of somewhat dense material.  I actually like the github wiki formatting of mermaid diagrams the best and it is easier to work with in audify as a regular browser link but that's more technical to setup I think.
	- [Google Play](https://play.google.com/store/apps/details?id=com.tangerinesoftwarehouse.audify)
	- [iOS](https://apps.apple.com/us/app/audify-read-aloud-web-browser/id1551265244)
- I start by asking chat GPT to do a literature review, finding the most up to date research on a topic along the lines of the following **click the deep research button in the chat box**:
	- *Can you generate a list of the most viewed research papers related to ME/CFS covering a broad range of theoretical mechanisms of action?  Include the last 20 years, peer reviewed only and conference papers/summaries, include a separate section for ongoing research/preprint/proposed but not completed research. Cover all potential mechanisms. Order it by number of citations.*
- Then follow up asking for a detailed meta-analysis at your reading comprehension level with special focus paid to your particular symptoms/conditions/comorbidities:
	- I use this custom GPT to generate a deep research question:
		- [Described Here on Reddit](https://www.reddit.com/r/ChatGPTPromptGenius/comments/1jbyp7a/chatgpt_prompt_of_the_day_the_deep_research_gpt/)
		- [Custom GPT on Chat GPT](https://chatgpt.com/g/g-67cf7a6be27c8191835abbb61a8f9bed-gptoracle-the-ai-research-meta-prompter)
		- Example Prompt:
			- *Can you help me generate a deep research prompt to look into the current state of ME/CFS research, generate a diagram that plots out a decision tree for determining root causes (to include symptom observation, medication trial, and testing (functional, lab, genetic, etc), and lifestyle, environment, practical aids.
			  
			  *I would like this very loosely geared to me - confirmed POTS, suspected Hyperadrenergic as primary phenotype, MCAS suspected and being treated, and ME/CFS being suspected but not treated due to patterns of extreme fatigue/post exertional malaise/brain fog/etc. While I want to ensure these co-morbidities are covered along with other potential/commonly comorbid conditions, I don't want to deviate from a research paper tone so just ensure those topics are covered.*
			  
			  *For diagrams - two in particular - a diagnostic algorithm listing the key testing that is called for by current research noting whether it is commonly available, available only at specialty hospitals/centers, or available only in research labs. Also - a disqualifying diagnosis algorithm for any disqualifying diagnoses that need to be ruled out before assuming ME/CFS is the source.*
			  
			  *Finally - a detailed analysis of potential causal mechanisms is desired along with the most up to date research, previously held and abandoned perspectives (to ensure you don't have an outdated doctor making a recommendation based on old best practices), and an outline of current/future research directions and implications.*
			  
		- Take the output and paste it into a new chat gpt chat along with your giant list of research papers from the first question and answer any questions it asks you, then wait 30 minutes to an hour for a pretty good review of current research, at a level you can understand, specific to your symptoms and comorbidities.  **make sure and click the deep research button in the chat box**:
		  
			- **Add this to the bottom with your research list pasted in:**
				- *Provide it in markdown format with embedded mermaid diagrams. Ensure that you surround text in diagram blocks with quotes to allow quotes and other special characters. Target obsidian compliant markdown as a copyable text block. Open to all sources of rigorous and validated research. **
				  
				  *Remain comparative across standards for the clinical diagnostic frameworks and treatment frameworks. Aim towards professional level of technical detail with enough elucidation for a well educated patient to navigate the paper. **
				  
				  *Focused more towards practical/available testing and treatment options only mentioning potential future medications if they are available for use in humans but pending agency approval for a new use. Please combine lit review and visual diagrams (only when useful without over-duplication). Include worldwide research, not limited to the USA.   Below is a list of relevant research papers ranked by citation count, do not limit your research to this but use it as a starting point:*
				  
				  *\[Insert Research Paper List Here]*
				  
			- [Example Output/chat request](https://github.com/sdt6585/AI-for-Dysautonomia/wiki/Deep-Research-Request-%E2%80%90-Example)

