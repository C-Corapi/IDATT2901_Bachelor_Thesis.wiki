
```mermaid
classDiagram
  direction LR

  class LocalTxtFile {
    +path: str
  }

  class DocumentText {
    +text: str
  }

  class FileLoader {
    <<service>>
    +load_file(path: str) str
    +load_txt_file(path: str) str
  }

  class PromptConstant {
    +name: str
    +content: str
  }

  class LlamaClient {
    <<service>>
    +model: "meta-llama/Llama-3.1-8B-Instruct"
    +generate(system_prompt: str, prompt: str, max_new_tokens=800, temperature=0.2) str
  }

  class Env {
    +API_TOKEN: str
    +.env optional
  }

  class LLMRequest {
    +system_prompt: str
    +user_prompt: str  %% document text
    +max_tokens: int
    +temperature: float
  }

  class LLMRawResponse {
    +content: str  %% expected JSON string
  }

  %% Relationships (exact runtime flow)
  LocalTxtFile --> FileLoader : read
  FileLoader --> DocumentText : returns
  PromptConstant --> LLMRequest : system_prompt
  DocumentText --> LLMRequest : user_prompt

  Env --> LlamaClient : config token
  LLMRequest --> LlamaClient : generate()
  LlamaClient --> LLMRawResponse : returns
```
