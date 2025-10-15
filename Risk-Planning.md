## Risk Planning

- **Media handling (photos, videos, microphone):**  
  There is a risk of complexity in implementing reliable and efficient handling of media capture and storage. Large files (videos, high-res photos) could impact performance, synchronization, and storage costs. Accessing the microphone also requires careful handling of permissions and privacy concerns.  
  *Potential solution:* Start with a simple implementation (e.g., compressed images, short audio snippets), rely on Firebase Storage for scalability, and establish clear permission prompts and user consent flows.

- **Content moderation (inappropriate or harmful content):**  
  Since users can add media and text memories, there is a risk that someone might post offensive, hateful, or otherwise inappropriate content. This could harm the community and expose the team to liability.  
  *Potential solution:* Implement a reporting system so that users can flag content or plan for basic automated filters (e.g., banned words, size/type checks on media). Consider defining moderation roles or escalation procedures early?

- **API quotas, billing, and key leakage (Google Maps/Firebase):**
   Why: Quota exhaustion breaks core flows; leaked keys incur costs.
   *Potential solution:* Restrict API keys by app/package & SHA-1; enable usage quotas/alerts; separate dev/prod keys; rotate keys; mock services in tests.