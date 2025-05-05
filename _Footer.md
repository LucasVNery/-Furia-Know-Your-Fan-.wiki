<html>
<body>
<!--StartFragment--><h3 data-start="2999" data-end="3035" class="">2. 📎 Upload e OCR de Documentos</h3>
<ul data-start="3037" data-end="3241">
<li data-start="3037" data-end="3086" class="">
<p data-start="3039" data-end="3086" class="">Recebe arquivos <code data-start="3055" data-end="3061">.jpg</code>, <code data-start="3063" data-end="3070">.jpeg</code>, <code data-start="3072" data-end="3078">.png</code>, <code data-start="3080" data-end="3086">.pdf</code></p>
</li>
<li data-start="3087" data-end="3143" class="">
<p data-start="3089" data-end="3143" class="">Converte PDFs para imagens com <code data-start="3120" data-end="3131">pdf2image</code> + <code data-start="3134" data-end="3143">poppler</code></p>
</li>
<li data-start="3144" data-end="3202" class="">
<p data-start="3146" data-end="3202" class="">Aplica OCR com Tesseract para extrair texto do documento</p>
</li>
<li data-start="3203" data-end="3241" class="">
<p data-start="3205" data-end="3241" class="">Texto é enviado para IA (OpenRouter)</p>
</li>
</ul>
<hr data-start="3243" data-end="3246" class="">
<h3 data-start="3248" data-end="3274" class="">3. 🧠 Validação com IA</h3>
<ul data-start="3276" data-end="3474">
<li data-start="3276" data-end="3324" class="">
<p data-start="3278" data-end="3324" class="">Modelo usado: <code data-start="3292" data-end="3324">meta-llama/llama-3-8b-instruct</code></p>
</li>
<li data-start="3325" data-end="3414" class="">
<p data-start="3327" data-end="3414" class="">Prompt padronizado: <em data-start="3347" data-end="3414">"Este texto parece ser de um documento oficial de identificação?"</em></p>
</li>
<li data-start="3415" data-end="3447" class="">
<p data-start="3417" data-end="3447" class="">IA responde com <code data-start="3433" data-end="3438">sim</code> ou <code data-start="3442" data-end="3447">não</code></p>
</li>
<li data-start="3448" data-end="3474" class="">
<p data-start="3450" data-end="3474" class="">Backend interpreta como:</p>
</li>
</ul>
<div class="_tableContainer_16hzy_1"><div tabindex="-1" class="_tableWrapper_16hzy_14 group flex w-fit flex-col-reverse">
Resposta da IA | Resultado Retornado
-- | --
sim | ✅ Documento de identificação válido
não | ❌ Documento não identificado como válido
outro/erro | ⚠️ Não foi possível avaliar com clareza

<div class="sticky end-(--thread-content-margin) h-0 self-end select-none"><div class="absolute end-0 flex items-end"><span class="" data-state="closed"><button class="bg-token-bg-primary hover:bg-token-bg-tertiary text-token-text-secondary my-1 rounded-sm p-1 transition-opacity group-[:not(:hover):not(:focus-within)]:pointer-events-none group-[:not(:hover):not(:focus-within)]:opacity-0"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-md-heavy"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg></button></span></div></div></div></div>
<hr data-start="4525" data-end="4528" class="">
<h2 data-start="4530" data-end="4561" class="">🔐 Segurança e Boas Práticas</h2>
<ul data-start="4563" data-end="4939">
<li data-start="4563" data-end="4626" class="">
<p data-start="4565" data-end="4626" class="">Somente arquivos <code data-start="4582" data-end="4588">.png</code>, <code data-start="4590" data-end="4596">.jpg</code>, <code data-start="4598" data-end="4605">.jpeg</code>, <code data-start="4607" data-end="4613">.pdf</code> são aceitos.</p>
</li>
<li data-start="4627" data-end="4694" class="">
<p data-start="4629" data-end="4694" class="">Uploads são salvos em diretório temporário com limpeza posterior.</p>
</li>
<li data-start="4695" data-end="4760" class="">
<p data-start="4697" data-end="4760" class="">Chaves como <code data-start="4709" data-end="4729">OPENROUTER_API_KEY</code> e Firebase são lidas do <code data-start="4754" data-end="4760">.env</code></p>
</li>
<li data-start="4761" data-end="4824" class="">
<p data-start="4763" data-end="4824" class=""><code data-start="4763" data-end="4769">.env</code> e <code data-start="4772" data-end="4791">firebase-key.json</code> estão ignorados no <code data-start="4811" data-end="4823">.gitignore</code>.</p>
</li>
<li data-start="4825" data-end="4883" class="">
<p data-start="4827" data-end="4883" class="">Validações rígidas com Pydantic em toda entrada externa.</p>
</li>
<li data-start="4884" data-end="4939" class="">
<p data-start="4886" data-end="4939" class="">CORS habilitado para integração com frontend Next.js.</p>
</li>
</ul>
<hr data-start="4941" data-end="4944" class="">
<h2 data-start="4946" data-end="4973" class="">📬 Endpoints Disponíveis</h2>
<h3 data-start="4975" data-end="4995" class=""><code data-start="4979" data-end="4995">POST /usuarios</code></h3>
<ul data-start="4997" data-end="5065">
<li data-start="4997" data-end="5035" class="">
<p data-start="4999" data-end="5035" class="">Recebe JSON com os dados de cadastro</p>
</li>
<li data-start="5036" data-end="5065" class="">
<p data-start="5038" data-end="5065" class="">Valida e salva no Firestore</p>
</li>
</ul>
<hr data-start="5067" data-end="5070" class="">
<h3 data-start="5072" data-end="5090" class=""><code data-start="5076" data-end="5090">POST /upload</code></h3>
<ul data-start="5092" data-end="5183">
<li data-start="5092" data-end="5128" class="">
<p data-start="5094" data-end="5128" class="">Recebe um arquivo de imagem ou PDF</p>
</li>
<li data-start="5129" data-end="5156" class="">
<p data-start="5131" data-end="5156" class="">Aplica OCR + Validação IA</p>
</li>
<li data-start="5157" data-end="5183" class="">
<p data-start="5159" data-end="5183" class="">Retorna status e análise</p>
</li>
</ul>
<hr data-start="5185" data-end="5188" class="">
<h2 data-start="5190" data-end="5232" class="">🗃️ Firestore: Estrutura dos Documentos</h2>
<pre class="overflow-visible!" data-start="5234" data-end="5425"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-[5px]">plaintext</div><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-sidebar-surface-primary text-token-text-secondary dark:bg-token-main-surface-secondary flex items-center rounded-sm px-2 font-sans text-xs"><span class="" data-state="closed"><button class="flex gap-1 items-center select-none py-1" aria-label="Copiar"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-sm"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copiar código</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-plaintext"><span><span>Collection: usuarios
└── Document ID: &lt;cpf&gt;
    ├── nome: string
    ├── cpf: string
    ├── dataNascimento: string
    ├── endereco: string
    └── interesses: array&lt;string&gt;
</span></span></code></div></div></pre>
<hr data-start="5427" data-end="5430" class="">
<h2 data-start="5432" data-end="5457" class="">✅ Considerações Finais</h2>
<ul data-start="5459" data-end="5696">
<li data-start="5459" data-end="5498" class="">
<p data-start="5461" data-end="5498" class="">Backend robusto, assíncrono e modular</p>
</li>
<li data-start="5499" data-end="5566" class="">
<p data-start="5501" data-end="5566" class="">IA incorporada melhora a <strong data-start="5526" data-end="5566">segurança na validação de documentos</strong></p>
</li>
<li data-start="5567" data-end="5619" class="">
<p data-start="5569" data-end="5619" class="">Firestore garante persistência simples e escalável</p>
</li>
<li data-start="5620" data-end="5696" class="">
<p data-start="5622" data-end="5696" class="">Ótimo para portfólios com integração real de OCR + IA + dados persistentes</p></li></ul><!--EndFragment-->
</body>
</html>


