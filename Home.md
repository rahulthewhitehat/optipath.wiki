**🧠 OptiPath - AI-Powered Resume Optimizer**
==================================

> _“A resume doesn’t just list your past — it shapes your future. Let AI refine your story.”_


**🧠 Overview**
---------------

**OptiPath** is an intelligent, AI-driven resume optimization platform designed to analyze resumes, highlight key strengths and weaknesses, and provide personalized, actionable suggestions for improvement. Built with a **Flutter Web frontend** and a **Python Flask backend**, OptiPath leverages **Google Gemini AI**, document parsing libraries, and a **Genetic Algorithm-based optimization engine** to deliver impactful and scalable results.

**🚀 Features**
---------------

### **✅ Resume Analysis**

*   Upload PDFs or HTML resumes for detailed analysis
    
*   AI feedback including **pros**, **cons**, and **suggestions**
    

### **🧬 Genetic Algorithm Optimizer**

*   Simulates evolution-like techniques to suggest resume improvements
    
*   Based on real-time performance metrics and AI feedback
    

### **🔍 Text Extraction**

*   **PyPDF2**: For standard PDFs
    
*   **Tesseract OCR**: For image-based or scanned resumes
    
*   **BeautifulSoup**: For parsing HTML files
    

### **📊 Visual Feedback**

*   Results shown dynamically using responsive Flutter widgets
    
*   Categorized insights: **Highlights**, **Issues**, and **Suggestions**
    

### **🛡️ Security & Performance**

*   Temporary file handling with auto-cleanup
    
*   Content validation & upload restrictions
    
*   Secure API integrations with Gemini
    

**🏗️ Architecture**
--------------------

### **Frontend – Flutter Web**

*   Fully responsive UI with Material Design
    
*   Supports PDF & HTML file upload
    
*   Real-time result rendering & UX animations
    
*   *   OptiPathApp: Entry point
        
    *   OptiPathHomePage: File upload & results display
        
    *   \_OptiPathHomePageState: Logic handling & state management
        

### **Backend – Python Flask**

*   *   File upload & validation
        
    *   Document parsing
        
    *   AI interaction
        
    *   Genetic algorithm processing
        
*   Gemini AI integration for text analysis
    
*   Clear separation of concerns with modular architecture
    

**🧠 Technologies Used**
------------------------

### **👨‍💻 Frontend**

*   **Flutter**
    
*   **Dart**
    
*   file\_picker, http, flutter\_web\_plugins
    

### **🧪 Backend**

*   **Python**
    
*   **Flask**
    
*   flask-cors, google-generativeai, pytesseract, PyPDF2, beautifulsoup4
    

**🎯 Use Case**
---------------

For students, job seekers, or professionals looking to:

*   Improve their resumes with **real-time AI feedback**
    
*   Receive **customized suggestions** based on job roles
    
*   Leverage **cutting-edge AI** and **genetic algorithms** to evolve their resumes
    

**📈 How It Works**
-------------------

1.  *   PDF or HTML
        
2.  *   PyPDF2 for text PDFs
        
    *   Tesseract OCR for scanned/image PDFs
        
    *   BeautifulSoup for HTML
        
3.  *   Gemini AI analyzes extracted text
        
    *   Outputs: Strengths, Weaknesses, Suggestions
        
4.  *   Improves resume content iteratively
        
    *   Uses simulated evolution to generate better versions
        
5.  *   Displayed to user with download option


**📌 Future Roadmap**
---------------------

*   ✅ Multi-format support (DOCX, TXT)
    
*   ✅ Resume score & rating system
    
*   ✅ Personalized job-match suggestions
    
*   ✅ Role-based resume variants
    
*   ✅ Login system & resume history tracking
    
*   ✅ Resume templates with real-time improvement
    

**🔐 Security Practices**
-------------------------

*   Secure file upload handling
    
*   CORS config & API key obfuscation
    
*   Input validation & sanitization
    
*   No persistent file storage – all processing is temporary
    
*   Rate limiting planned for future scalability

> _“In a world where first impressions are scanned, parsed, and ranked — OptiPath ensures yours makes impact, not noise.”_