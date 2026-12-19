# Lab: Similarity Search on Employee Records using Python and ChromaDB

## 📌 Aim
To implement similarity search on employee records using Python and ChromaDB by generating vector embeddings, storing employee information, and retrieving similar records based on a given query.

## 🎯 Learning Objectives
After completing this lab, you will be able to:

- Create a ChromaDB collection for employee records.
- Store employee-related information in a vector database.
- Generate numerical representations (vector embeddings) from employee data.
- Perform similarity searches using query embeddings.
- Retrieve and display relevant employee records based on similarity.

## 🛠️ Technologies Used
- Python
- ChromaDB
- Sentence Transformers
- NumPy
- Jupyter Notebook

## 📦 Installation

Install the required libraries:

```bash
pip install chromadb sentence-transformers numpy pandas
```

## ⚙️ Implementation Workflow

1. Import the required Python libraries.
2. Prepare the employee dataset.
3. Initialize the ChromaDB client.
4. Create an employee collection.
5. Generate vector embeddings for employee records.
6. Store employee data and embeddings in ChromaDB.
7. Execute similarity search using a query.
8. Display the most relevant employee records.

## 🔍 Expected Output

The system retrieves employee records that are semantically similar to the given search query.

Example query:

```text
Find employees who have Python and Machine Learning skills.
```

The output displays relevant employee information based on vector similarity.

## 📚 Key Concepts

- **Vector Embeddings:** Numerical representations of textual employee information.
- **ChromaDB:** A vector database used to store and retrieve embeddings.
- **Similarity Search:** Identifying records that are semantically similar to a given query.
- **Semantic Search:** Finding relevant information based on meaning rather than exact keyword matching.

## 🚀 Conclusion

Successfully implemented similarity search on employee records using Python and ChromaDB. The experiment demonstrates how vector embeddings and vector databases can be used to retrieve relevant employee information efficiently.

## 👩‍💻 Author
Anuksha K
