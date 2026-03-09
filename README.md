# DESAFIO-QA-BEEDOO-2026

Este repositório contém a documentação técnica, cenários de teste e relatórios de bugs referentes ao desafio de **Analista de Qualidade de Software Júnior (2026)**. O foco do projeto é o módulo de gerenciamento (cadastro e listagem) de cursos.

---

## 🚀 1. Exploração da Aplicação

### **Objetivo da Aplicação**
A aplicação funciona como um **Gerenciador de Catálogo de Cursos**. O objetivo central é permitir que administradores organizem uma oferta de treinamentos (gerenciando nomes, descrições, datas e vagas), para que o usuário final visualize as opções disponíveis em uma lista estruturada de cards.

### **Principais Fluxos Disponíveis**
* **Fluxo de Cadastro:** Entrada de dados via formulário (Nome, Descrição, Instrutor, Datas, Vagas, Tipo de curso e links de acesso).
* **Fluxo de Listagem:** Visualização dinâmica dos cards com as informações persistidas.
* **Fluxo de Gerenciamento (Exclusão):** Acionamento do botão "Excluir curso" em cada card na tela de listagem.
* **Fluxo de Navegação:** Alternância entre as telas através do menu superior.

### **Pontos Críticos para Teste**
* **Integridade e Persistência de Dados:** Garantir que o curso salvo reflita exatamente o que foi digitado.
* **Regras de Negócio (Lógica de Datas e Vagas):** Impedir inconsistências como Data de Fim anterior ao Início ou vagas negativas.
* **Validação de Formulário:** Garantir que campos obrigatórios não sejam enviados vazios.
* **Resiliência de Layout:** Validar o comportamento da interface com textos excessivamente longos.

---

## 🧠 2. Estratégia e Raciocínio de Testes

### **Análise Inicial e Raciocínio**
Minha análise foi fundamentada em sessões de **Testes Exploratórios**, estruturadas através de *Charters*. Esta abordagem permitiu entender as nuances da aplicação antes da formalização dos casos de teste.

* **Sessão 1 (Cadastro):** Focada em limites de entrada. Identifiquei que o sistema é permissivo, aceitando campos vazios e datas cronologicamente impossíveis.
* **Sessão 2 (Listagem):** Focada em UI/UX. Notei que o layout dos cards é dependente do tamanho do texto e identifiquei uma falha grave onde a exclusão exibe mensagem de sucesso, mas não remove o dado.

### **Decisões Tomadas**
1.  **Uso de Gherkin:** Sintaxe *Dado/Quando/Então* para facilitar a leitura por todo o time e garantir clareza no comportamento esperado.
2.  **Foco em Regras de Negócio:** Priorização de validações lógicas (datas e valores) em vez de apenas visuais.
3.  **Priorização por Risco:** Foco inicial no "Caminho Feliz" e, em seguida, em cenários de exceção que poderiam comprometer o banco de dados ou a experiência do usuário.

---

## 📊 3. Documentação e Evidências

Abaixo estão os links para a documentação completa gerada durante o desafio:

* **[Planilha de Cenários e Casos de Teste(Google Sheets)](https://docs.google.com/spreadsheets/d/1RQSDZDQm3YkjLV75I2i0w11HKhporrmsrsGUHI4ERcQ/edit?usp=sharing)**
* **[Evidências de Execução(Google Drive)](https://drive.google.com/drive/folders/1pxkHu0CWeNsezhzgFovY0remiohRTOxO?usp=sharing)**


