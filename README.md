# C-digo-Limpo-e-a-Evolu-o-das-Boas-Pr-ticas-de-Programa-o
Estudo de boas praticas de programação com a ferramenta NotebookLM da Google
Guia de Código Limpo (Clean Code) 🚀
Este repositório resume os fundamentos de código limpo explorados no NotebookLM, focando na escrita de softwares legíveis, sustentáveis e profissionais.
🌟 Princípio Central
Código limpo não é escrito apenas para o computador, mas para seres humanos
. A legibilidade é essencial porque passamos muito mais tempo lendo código do que escrevendo-o
.
🛠️ Pilares Fundamentais
1. Nomes Significativos
Revelação de Intenção: O nome deve explicar por que existe e o que faz
.
Padrão: Use substantivos para variáveis e classes; use verbos para funções e métodos
.
Evite Desinformação: Fuja de nomes genéricos como a, x ou temp
.
2. Funções Pequenas e Focadas
Responsabilidade Única (SRP): Uma função deve fazer apenas uma coisa e fazê-la bem
.
Argumentos: Limite o número de argumentos para facilitar testes e compreensão (idealmente 0 a 2)
.
3. Simplicidade no Design
DRY (Don't Repeat Yourself): Evite duplicidade de lógica; centralize o conhecimento em um único lugar
.
KISS (Keep It Simple, Stupid): A solução mais simples é geralmente a melhor. Evite sobre-engenharia
.
YAGNI (You Aren't Gonna Need It): Não adicione funcionalidades para o futuro até que sejam realmente necessárias
.
📝 Melhores Práticas
Comentários: Devem ser o último recurso. Refatore o código para torná-lo autoexplicativo
.
Formatação: Mantenha uma indentação consistente (4 espaços no Python) para guiar o cérebro na identificação de blocos lógicos
.
Tratamento de Erros: Use blocos try-catch e nunca ignore erros silenciosamente
