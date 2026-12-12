# Erfan Roozitalab

Full-stack engineering / applied AI / infrastructure

I build business software and keep it running. I work on the parts that have to agree: the screen someone uses, the record it changes, and the services that keep both available.

<details>
<summary><strong>Notes from a design review</strong></summary>

- **If the same request arrives twice, what changes?** Retrying after a timeout shouldn’t perform the action twice.
- **When can the interface say “done”?** Once the system has recorded the outcome, not when it has merely accepted the request.
- **What happens when an automation can’t verify the result?** It should hand off with enough context for someone to continue without starting over.
- **Can we roll back the release without rolling back valid work?** An application rollback shouldn’t erase records created while the new version was live.

</details>
