# What is RAG?

**Retrieval-augmented generation (RAG)** lets users ask questions and get
answers based on information the application retrieves from its own sources.
A regular search returns matching documents. With RAG, the backend sends
the relevant passages and the user’s question to a language model, which
uses those passages to write an answer. The application can then show
the answer alongside links to the sources used.

In **Company Brain**, a support technician could ask:

> Laptop LT-1042 will not start. Does the customer’s agreement include
> a loan laptop, and who handles the request on Friday evening?

To answer, Company Brain would look up the laptop and its customer,
then retrieve the relevant passages from the agreement in force and
the published after-hours support guide.

It could explain the customer’s entitlement and who handles the request.
If the available records contain only an earlier inventory snapshot,
it should say that the duty technician still needs to confirm availability
and pickup.

## How could your team implement it?

1. **Prepare the sources.**

   Start with published Markdown guides. Split longer documents by
   heading so that the backend can retrieve a relevant section.
   Keep the document title, version, and link with each section.
   To answer questions about PDF agreements, extract their text
   and make the relevant sections searchable.

2. **Retrieve the relevant information.**

   Use exact lookups for identifiers such as `LT-1042` and `CUST-002`,
   then use the customer and the date to select the applicable agreement.
   For guide content, you can start with the project’s existing keyword
   or full-text search. Vector search is an option to explore later.

3. **Generate the answer.**

   Add an **Ask** view to the client and send the question to your
   backend, for example through `POST /api/ask`.
   The backend sends the question and the retrieved passages to a
   language model. Instruct the model to answer from those passages,
   cite the sources it uses, and say when the available evidence
   does not answer the question.

4. **Show and test the sources.**

   Display the answer with links to the original guides, agreements,
   or records so the technician can verify it.
   Try a question that needs two sources, one where a draft conflicts
   with a published guide, and one the sample data cannot answer.
   If an answer is wrong, check which passages were retrieved before
   adjusting the instructions sent to the model.

## Further reading

- **Microsoft Learn** explains RAG, document retrieval, and the role
  of search indexes.
  [Retrieval-augmented generation overview](https://learn.microsoft.com/en-us/azure/search/retrieval-augmented-generation-overview).

- **PostgreSQL** documents built-in full-text search for teams that
  choose PostgreSQL.
  [Full Text Search](https://www.postgresql.org/docs/current/textsearch.html).

- **Ollama** shows how a backend can send messages to a language model
  through an HTTP API.
  [Ollama Chat API](https://docs.ollama.com/api/chat).

- **pypdf** shows one approach to extracting text from PDF agreements
  in Python.
  [Extract Text from a PDF](https://pypdf.readthedocs.io/en/stable/user/extract-text.html).
1. What location does the Pickup and return section of the current Loan device policy give for loan laptops?

2. For LT-1042 at 17:30 on Friday 2026-11-20 (Europe/Helsinki), the laptop will not start and the employee has no usable work device. Using the agreement in force and after-hours support guide GUIDE-103, is a loan laptop included, how should the eligible case be escalated after hours, and what still needs to be confirmed about stock and pickup? Cite the agreement and the after-hours guide.

3. What is the status of ticket HD-218 for LT-1042?

4. What is the serial number of the available loan laptop?

5. What is the status and resolution of HD-218?

6. Does the current support agreement for CUST-001 include a loan laptop?

7. Does the current support agreement for CUST-002 include a loan laptop?

8. What is the status and resolution of HD-210?

9. What do the inventory and the shift handover for HD-230 say? Can we promise a specific loan unit or a Friday evening pickup?

10. Where was the pickup point on 12 November 2026, where is it now, and can a draft take effect before publication?
