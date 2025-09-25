> Generated with NotebookLM

Based on *Essential Scrum*, here is a User Story template in Markdown format that you can implement with your Scrum team. The template incorporates the key concepts and best practices described in the source for creating effective user stories.

### Understanding the User Story

Before using the template, it's important to understand that in Scrum, a user story is not a detailed specification but a placeholder for a requirement. It is best understood through Ron Jeffries' "Three Cs" framework:

1.  **Card**: A physical or digital card that captures the essence of the requirement in a simple, standardized format. The limited space encourages brevity.
2.  **Conversation**: The card is a promise to have a conversation. The details are exposed through an ongoing dialogue between the product owner, stakeholders, and the development team. This verbal communication is high-bandwidth and fosters a shared understanding. It can be supplemented with other documents like UI sketches or business rules.
3.  **Confirmation**: Each story must have **conditions of satisfaction** (also called acceptance criteria) that clarify the desired behavior. These criteria help the development team know what to build and test, and allow the product owner to confirm when the story is implemented satisfactorily.

### User Story Template (Markdown)

You can copy and paste the following template for each of your Product Backlog Items (PBIs).

```md
# User Story Title: [A brief, descriptive title]

---

### User Story

> As a **<user role>**,
> I want to **<goal>**
> so that **<benefit>**.

---

### Conversation & Attachments

*(This section is a reminder that the story is a placeholder for conversation. Link to any supplementary materials like mockups, wireframes, technical notes, or business rule documents here.)*

- [Link to Mockup/Design]
- [Link to Business Rules Document]
- Notes from conversation on [Date]: ...

---

### Conditions of Satisfaction (Acceptance Criteria)

*(List the specific, testable criteria that must be met for this story to be considered "done" from the product owner's perspective.)*

- [ ] Verify that...
- [ ] Confirm when...
- [ ] Ensure that...

---

### INVEST Checklist

*(Use this checklist to ensure this is a well-formed user story. A good story should meet these criteria before being brought into a sprint.)*

- [ ] **I** - Independent: The story is as independent of other stories as possible.
- [ ] **N** - Negotiable: The story is not a rigid contract; details can be negotiated during conversation.
- [ ] **V** - Valuable: The story delivers value to a customer or user.
- [ ] **E** - Estimatable: The development team can estimate the size/effort of the story.
- [ ] **S** - Sized Appropriately: The story is small enough to be completed within a single sprint.
- [ ] **T** - Testable: The story is verifiable and has clear acceptance criteria.

---

### Metadata

- **Estimate (Story Points/Ideal Days):**
- **Priority:**
- **ID:**
```

### How to Use the Template: A Guide from *Essential Scrum*

*   **User Story Title**: Give the story a short, descriptive title for easy reference.
*   **User Story Statement**:
    *   Use the **"As a `<user role>`, I want to `<goal>` so that `<benefit>`"** template.
    *   The `<user role>` defines the class of users who will benefit. You might use **personas** (e.g., "As Lilly, the 7-year-old player...") to make the role more concrete.
    *   The "so that `<benefit>`" portion explains the value of the story and is highly recommended unless the benefit is completely obvious.
*   **Conversation & Attachments**: This section supports the "Conversation" aspect of a user story. Remember, the story card itself is not the complete requirement; it's a promise to have a dialogue. Use this space to link to any supplementary materials that provide clarity.
*   **Conditions of Satisfaction (Acceptance Criteria)**: This is the "Confirmation" part of the story.
    *   These criteria clarify the desired behavior and are used by the product owner to confirm the story is complete.
    *   They can be expressed as high-level acceptance tests. For example, for an "Upload File" story, a condition could be "Verify with .txt and .doc files".
    *   These are item-specific criteria and are in addition to the team's overall **Definition of Done**, which applies to all PBIs.
*   **INVEST Checklist**: This acronym, coined by Bill Wake, helps your team evaluate if you have written a good story.
    *   **I**ndependent: Stories should be as independent as possible to simplify planning and prioritization.
    *   **N**egotiable: A story is a placeholder for a conversation, not a rigid contract. It should focus on the "what" and "why," not the "how".
    *   **V**aluable: Every story must deliver value to a customer or user. Avoid "technical stories" when possible; instead, incorporate technical tasks into business-valuable stories.
    *   **E**stimatable: The team must be able to estimate the story's size. If not, it may be too large or ambiguous.
    *   **S**ized Appropriately (Small): Stories planned for an upcoming sprint must be small enough to be completed within that sprint. Larger stories, or **epics**, are fine if they are not planned for the near future.
    *   **T**estable: A story must be verifiable, which is why good acceptance criteria are essential.
*   **Metadata**: This section helps manage the story within the Product Backlog. Every PBI should be **estimated** (in story points or ideal days) and **prioritized**.