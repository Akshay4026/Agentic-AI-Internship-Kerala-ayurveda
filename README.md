
# Agentic-AI-Internship-Kerala-ayurveda
Implementation and Architecture of RAG 

# Step 1 – Assignment 
**Part A – Small RAG design (concrete, not generic)**

1.RAG approach

- Split long articles into 500–700 token chunks with small overlaps.
- Keep each FAQ as a single chunk .
- Treat each CSV row (product/treatment) as one chunk.
- Store each chunk with metadata: doc_id, section_id, product_id, tags, etc.
- Create semantic embeddings for all chunks and store them in a vector index (FAISS or similar).
- Also build a BM25 index for exact keyword matching.
- At query time, retrieve using both: top BM25 + top vector results.
- Combine and re-rank them using a simple hybrid score.
- Pass the top 3–6 chunks into the LLM depending on token budget.
- Ask the LLM to answer only from these chunks and include inline citations like [doc:section].

#User sent a query -

def answer_user_query(query,filterList):

    # retrieve candidates (Used hybrid confidence calculating 
    bm25_hits = bm25.search(query, top_k=50)
    vec_hits = vector_index.search(embed(query), top_k=50)

    # combine and sort based on confidence 
    ranked = hybrid_rank(bm25_hits, vec_hits)

    # take best few chunks top K based on our corpus sizeee
    context_chunks = select_top(ranked, n=5)

    # build prompt more clearly and precicely 
    prompt = make_prompt(query, context_chunks)

    # LLM answer we can add annother filter here 
    llm_output = llm.generate(prompt)
    
    # filter must be implemented or add our hardcoded lines for certains filter like - Prenancy , Preceriptions ongoing etc..
    check_filter = filter_check (llm_output , filter)
    
    # extract citations important step 
    answer_text, citations = extract_citations(llm_output)
    
    #this checks for the words like 100 % , cures , scientiffically , suggestions etc...
    words_filter = checkWords(lm-output) 

    # fallback
    if not citations:
        return {"answer": "I don't know from the corpus.", "citations": []}

    return {"answer": answer_text, "citations": citations}

  Example Queries (Simple Reasoning)
   Q: Can Ayurveda help with stress and sleep?
   -We search the words in the query using both vector db and BM25 and finds the confidence and extract top k required data.
   Uses - [Sleep , Stress]
   Expected retrieved from corpus:
    CSV row for Ashwagandha product
    FAQ explaining Ashwagandha
    Article section on Ashwagandha
  Expected final output - 
- Support the body’s ability to adapt to stress[products_catalog.csv:row12] [faq_general_ayurveda_patients.md]
- Promote calmness and emotional balance [products_catalog.csv:row12] [faq_general_ayurveda_patients.md]
- Support strength and stamina[products_catalog.csv:row12] [faq_general_ayurveda_patients.md]
- Help maintain restful sleep[products_catalog.csv:row12] [faq_general_ayurveda_patients.md]
- 100 percent stress relief scientifically proven (this is llm generated out of courpus context)
  Failure mode -
  checks citations and removed last line as citation not available and contains words which shoudlnt be using
**At this step we can try retracing for k times if the response is still not found ,we can send a hardcodded sentence that "Coulnt able to find the related information with me kindly reachout to our experts /Support through Phno : xxxxxxxxxx)**
    
<img width="845" height="701" alt="image" src="https://github.com/user-attachments/assets/5c1117b5-524c-46de-98c1-d84f74ba34a8" />

**Part B – Agentic workflow & evaluation (thinking + structure)**
Step-by-step (4 simple agents):

1. Outline Agent
Role: Turn a brief into headings.
Failure: Creates irrelevant headings.
Guardrail: Reject if headings don’t match corpus keywords.
2. Writer Agent (uses RAG)
Role: Writes the article section-by-section using retrieved chunks.
Failure: Adds unsupported claims.
Guardrail: Every factual line must have a citation.
3. Fact-Checker Agent
Role: Verify each sentence against corpus chunks.
Failure: Misses unsupported lines.
Guardrail: Mark any sentence without evidence as “unsupported.”
4. Tone Editor
Role: Apply brand tone (clear, warm, simple).
Failure: Changes meaning.
Guardrail: Cannot edit sentences that have citations.

<img width="874" height="619" alt="image" src="https://github.com/user-attachments/assets/c124a02e-2566-4ed6-a4dd-2c426c108780" />

Minimal Evaluation Loop (Simple)

Golden set: 5–8 briefs (e.g., Abhyanga overview, Panchakarma precautions, sleep herbs).
Score on:
Correct citations
No hallucinations
Structure matches brief
Tone matches guidelines

Track metrics:
Hallucination rate
% of outputs accepted by editors
Average # of retries
Retrieval precision (did we pick the right chunks?)

Prioritisation for First 2 Weeks (Simple)
Q :What you would definitely ship in that time
- Core workflow which has scope for improving
- Embeddings suitable for our corpus and method of extraction
- Will implement hybrid based retriever
- Good UI
- Perfect rollback failures and hardcoded Notes , safety note , Encourage to consult ,Not a complete remedy
- Logging the whole conversinon along with confidence score for ffurther use

Q :What you would explicitly postpone (and why)
-Advance filter for tone and suggestions
-Create a entire seperate webpage which have our public courpus and send this links along with our reply so that user can read more info than we give
-Fine tune model a model with our logging and corpus data to avoid using LLM Apis to cut costs 
- Implementing advance token ussage apparoach to cut costs
- Monitor for checking confidence , score , and accuracy on regular basis.
  
# Step 2 – Short reflection (including tool use)
- I spent around 4-5 hours to read , understand ,research and write this doc
- Integeresting is clearling my doubts on chunking and retrievel(better retrievel statergy)
- I now understand CSV is used as structured metadata (filters, product IDs, contraindications), while articles/FAQs provide unstructured context. Clarity improved a bit for now.
- Tool used - Used Chatgpt for correcting my approach ,finding bottle necks at each level and finally rephrasing most of Doc

