## How this repository works

This repository provides a framework for building and running multi-agent workflows using OpenAI models and tools.  
You can create agents, define their instructions and tools, and orchestrate complex workflows including handoffs, guardrails, and tracing.

Explore the [`examples/`](examples/) directory for ready-to-run agent workflows, including basic agents, tool usage, handoffs, parallelization, and more.

## How to run this repository

1. **Clone the repository**
   ```sh
   git clone https://github.com/your-username/openai-agents-js.git
   cd openai-agents-js
   ```

2. **Install dependencies**
   ```sh
   pnpm install
   ```

3. **Set your OpenAI API key**

   Create a `.env` file in the project root with:
   ```
   OPENAI_API_KEY=your-openai-api-key-here
   ```

4. **Build the project**
   ```sh
   pnpm build
   ```

5. **Run an example**
   For example, to run the basic agent example:
   ```sh
   pnpm examples:basic
   ```

   You can try other examples listed in the [`examples/`](examples/) directory as well.

6. **(Optional) Run documentation locally**
   ```sh
   pnpm docs:dev
   ```
   Then visit [http://localhost:4321](http://localhost:4321) in your browser.

---

I am excited to share and improve this Agents SDK as an open source project, and welcome contributions and ideas from the community.

For more details, see the [documentation](https://openai.github.io/openai-agents-js) or explore the [`examples/`](examples/) directory.