📧 Email Labeling Agent (Email Labeling Agent.json)
This workflow automatically categorizes and labels new emails using AI, dramatically improving inbox management.

Gmail Trigger: The trigger point, set to poll for new emails.

Text Classifier (Langchain): The AI component that takes the email's snippet and subject line as input. It uses a strict system prompt to classify the text into one of seven defined categories:

Sponsor

Business

Security

Other

Educational

Personal

Action-Required

Mistral Cloud Chat Model (Language Model): Provides the classification intelligence for the Text Classifier.

Label Gmail Nodes: A series of separate Gmail nodes (e.g., Sponsor Label, Business Label, Action Required Label, etc.). The Text Classifier node branches the workflow to the corresponding node based on the classification result, which then applies the appropriate Gmail label ID to the original message.
