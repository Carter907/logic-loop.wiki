### LLM used for Project
This project uses the meta [Ollama](https://github.com/ollama/ollama) models.

Here is the prompt for the mapped object:
```
Generate a Propositional Logic question with 4 answer choices and a correct answer.
Do not include any explanations, only provide a RFC8259 compliant JSON response following this format without deviation.s
Remove the ```json markdown surrounding the output including the trailing "```"
{format}
```