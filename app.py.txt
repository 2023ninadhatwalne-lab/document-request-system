# Document Request System Simulation

class DocumentRequest:
    def __init__(self, student_name, doc_type):
        self.student_name = student_name
        self.doc_type = doc_type
        self.status = "Pending"

    def approve(self):
        self.status = "Approved"

    def display(self):
        print(f"Student: {self.student_name}")
        print(f"Document: {self.doc_type}")
        print(f"Status: {self.status}")

req = DocumentRequest("Ninad", "Bonafide Certificate")

print("Request Created")
req.display()

req.approve()

print("\nAfter Approval:")
req.display()
