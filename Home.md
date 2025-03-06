_Welcome to the buscador-de-pdf wiki!_

# Wiki do Projeto: Buscador de Termos em PDF

Bem-vindo à Wiki do projeto **Buscador de Termos em PDF**! Aqui você encontrará informações detalhadas sobre o projeto, como configurá-lo, usá-lo e contribuir.

---

## Índice

1. [Visão Geral](#visão-geral)
2. [Funcionalidades](#funcionalidades)
3. [Configuração](#configuração)
4. [Como Usar](#como-usar)
5. [Exemplos](#exemplos)
6. [Personalização](#personalização)
7. [Contribuição](#contribuição)
8. [Perguntas Frequentes (FAQ)](#perguntas-frequentes-faq)
9. [Licença](#licença)
10. [Contato](#contato)

---

## Visão Geral

O **Buscador de Termos em PDF** é um script Python que permite buscar termos específicos em arquivos PDF dentro de uma pasta e suas subpastas. Ele suporta buscas por termos individuais e combinações de termos (usando `&`). O script exibe os resultados no terminal e gera um PDF com as páginas relevantes e os termos destacados.

---

## Funcionalidades

- **Busca recursiva**: Procura termos em todos os PDFs de uma pasta e subpastas.
- **Suporte a múltiplos termos**: Busca por vários termos de uma vez.
- **Combinações de termos**: Use `&` para buscar páginas que contenham todos os termos especificados.
- **Exibição de contexto**: Mostra trechos do texto com 70 caracteres antes e depois do termo.
- **Geração de PDF**: Cria um novo PDF com as páginas relevantes e os termos destacados.

---

## Configuração

### Pré-requisitos

- Python 3.x instalado.
- Biblioteca PyMuPDF (`fitz`) instalada.

### Instalação

1. Clone este repositório ou baixe o script `buscador.py`.
2. Instale a biblioteca PyMuPDF:
   ```bash
   pip install pymupdf
   ```
3. Crie um arquivo `termos.txt` na mesma pasta do script. Adicione os termos de busca, um por linha. Para combinações de termos, use `&`:
   ```
   Gustavo
   Carneiro
   Gustavo & Carneiro
   Telecomunicações
   ```

---

## Como Usar

1. Coloque os arquivos PDF na pasta onde o script será executado (ou em subpastas).
2. Execute o script:
   ```bash
   python3 buscador.py
   ```
3. O script exibirá os resultados no terminal e gerará dois arquivos:
   - `Resultados_<DATA_HORA>.pdf`: PDF com as páginas relevantes e termos destacados.

---

## Exemplos

### Arquivo `termos.txt`
```
Gustavo
Carneiro
Gustavo & Carneiro
Telecomunicações
```

### Saída no Terminal
```
Processando: ./exemplo.pdf

Arquivo: ./exemplo.pdf
Página: 5
Termo: Gustavo
Contexto: [...] trecho com a palavra Gustavo [...]
================================================================================

Arquivo: ./exemplo.pdf
Página: 10
Termos combinados: Gustavo & Carneiro
================================================================================
```

### Arquivos Gerados
- `Resultados_20231025_1430.pdf`: PDF com as páginas que contêm os termos.
- `Resultados.txt`: Relatório textual com todas as ocorrências.

---

## Personalização

- **Termos de busca**: Edite o arquivo `termos.txt` para adicionar ou remover termos.
- **Contexto no terminal**: O script exibe 70 caracteres antes e depois do termo. Para alterar, modifique o valor no código:
  ```python
  trecho = texto[max(0, inicio-70):min(len(texto), fim+70)]
  ```

---

## Contribuição

Contribuições são bem-vindas! Siga estas etapas:

1. Faça um fork do projeto.
2. Crie uma branch para sua feature (`git checkout -b feature/nova-feature`).
3. Commit suas mudanças (`git commit -m 'Adicionando nova feature'`).
4. Push para a branch (`git push origin feature/nova-feature`).
5. Abra um Pull Request.

---

## Perguntas Frequentes (FAQ)

### 1. O script funciona em PDFs protegidos por senha?
Não, o script não suporta PDFs protegidos por senha.

### 2. Posso usar o script em sistemas operacionais diferentes?
Sim, o script é compatível com Windows, macOS e Linux, desde que o Python 3.x e o PyMuPDF estejam instalados.

### 3. Como faço para aumentar o tamanho do contexto exibido?
Modifique o valor `70` no código para o número desejado de caracteres:
```python
trecho = texto[max(0, inicio-70):min(len(texto), fim+70)]
```

### 4. O script funciona com PDFs escaneados?
Não, o script não funciona com PDFs escaneados (imagens). Ele depende de texto extraível.
- Uma dica!: Para usar o software em documentos escaneados (sem reconhecimento OCR), abra o arquivo no navegador Google Chrome. A nova versão extraí o texto automaticamente, depois é só salvar o arquivo e usar o programa.

---

## Licença

Este projeto está licenciado sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

---

## Contato

Se tiver dúvidas ou sugestões, entre em contato:

- **Nome**: Gustavo Carneiro
- **Telegram**: [Lieva](http://t.me/lievasomal)
- **GitHub**: [quietbytesilence](https://github.com/quietbytesilence)

---

## Agradecimentos

- À comunidade Python por fornecer ferramentas incríveis.
- Aos mantenedores do PyMuPDF por uma biblioteca poderosa para manipulação de PDFs.
