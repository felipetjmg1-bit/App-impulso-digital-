# Baseline de engenharia: Impulso Digital Web

> Estado registrado a partir do escopo público do repositório. Não é certificação, aprovação institucional ou validação independente.

## Identificação e maturidade
- **Projeto:** Impulso Digital Web
- **Maturidade observada:** Demonstração web
- **Responsável:** Impulso Digital Soluções em IA
- **Repositório:** https://github.com/felipetjmg1-bit/App-impulso-digital-

## Escopo verificável
Aplicação de apresentação corporativa com painel, portfólio, ferramenta XAI e assistente; há endpoints Express/Gemini e também conteúdo simulado. Não tratar painel como telemetria real sem fonte conectada.

## Arquitetura observável
TypeScript/JavaScript; interface web; Express; integração Gemini opcional.

## Reprodução
Consulte o [README](../README.md), os manifestos e os documentos de arquitetura. Se o projeto for conceitual, registre os métodos de análise e as referências, sem inventar comandos de runtime.

## Plano mínimo de validação
Executar instalação/build/testes; testar endpoints sem credenciais, erros de provedor, estados simulados e acessibilidade; mapear dados reais vs mocks.

## Segurança, privacidade e limites
Não expor chaves Gemini; informar quando prompts são enviados ao provedor; não apresentar métricas demonstrativas como dados empresariais reais.

## Critérios para evolução
- [ ] Requisitos e limites explicitados.
- [ ] Instalação/reprodução documentada.
- [ ] Testes ou ensaios apropriados executados e registrados.
- [ ] Dependências, dados e serviços externos identificados.
- [ ] Riscos de segurança, privacidade e conformidade revisados.
- [ ] Versão, changelog e evidências atualizados.

## Manutenção
Manter este documento sincronizado com o código e a documentação. Separar **conceito**, **simulação**, **protótipo**, **implementação**, **teste** e **validação independente**.
