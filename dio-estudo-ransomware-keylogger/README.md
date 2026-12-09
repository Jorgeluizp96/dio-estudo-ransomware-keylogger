# Simulando um Malware de Captura de Dados Simples em Python e Aprendendo a se Proteger

Repositório criado para a entrega do desafio prático da **DIO**, documentando em ambiente 100% controlado o funcionamento básico de **Ransomware** e **Keylogger** em Python, além das principais estratégias de defesa e prevenção.

> **Aviso:** Projeto com fins estritamente educacionais. Todos os conceitos e testes foram estudados em ambiente seguro e isolado.

---

## 1. Ransomware Simulado
Um ransomware sequestra arquivos por meio de criptografia e exige pagamento (resgate) para devolver o acesso.
- **Arquivos de teste:** Criação de arquivo `.txt` fictício em uma pasta isolada (`test_files`) para testar sem afetar o sistema.
- **Criptografia e Resgate:** Uso da biblioteca `cryptography` (Fernet) para gerar uma chave simétrica (`.key`), criptografar o arquivo da pasta de teste e gerar uma mensagem simulando o pedido de resgate (`LEIA ISSO.txt`).
- **Descriptografia:** Execução do script de recuperação que lê a chave salva e restaura o arquivo original.

### Evidências do Teste
![Arquivo criptografado](./images/01-arquivo-criptografado.png)
![Mensagem de resgate](./images/02-mensagem-resgate.png)
![Arquivo restaurado](./images/03-arquivo-restaurado.png)

---

## 2. Keylogger Simulado
Um keylogger monitora e registra silenciosamente as teclas digitadas pelo usuário para capturar dados sensíveis (como senhas e informações pessoais).
- **Captura de teclas:** Uso da biblioteca `pynput` para escutar os eventos do teclado e gravar o conteúdo em um arquivo `log.txt`.
- **Furtividade:** Execução com extensão `.pyw` no Windows, permitindo que o script rode em segundo plano sem abrir janela de terminal (visível apenas no Gerenciador de Tarefas como `pythonw.exe`).
- **Envio automático:** Estudo do uso da biblioteca `smtplib` para envio automatizado dos dados coletados por e-mail.

### Evidência do Teste
![Log de teclas capturadas](./images/04-keylogger-log.png)

---

## 3. Reflexão sobre Defesa e Prevenção
Compreender como esses ataques exploram falhas técnicas e brechas humanas ajuda a aplicar camadas reais de proteção:
- **Antivírus:** Detecta assinaturas conhecidas e comportamentos anômalos, como criptografia em massa de arquivos ou processos ocultos capturando o teclado.
- **Firewall:** Controla o tráfego de rede e bloqueia conexões de saída não autorizadas, impedindo que um keylogger envie dados via SMTP ou se comunique com servidores externos.
- **Sandboxing:** Executa arquivos suspeitos em ambientes isolados (como máquinas virtuais) antes de rodá-los no sistema principal, contendo possíveis danos.
- **Conscientização do usuário:** A maioria das infecções começa por engenharia social. Evitar links suspeitos, anexos desconhecidos e softwares piratas é a principal barreira preventiva.
- **Backups:** Manter cópias atualizadas dos arquivos fora da máquina principal (nuvem ou HD externo) anula o impacto de um ransomware.

---

## 4. Bibliotecas e Conceitos Estudados
- **Python 3**
- `cryptography` (Fernet)
- `pynput`
- `smtplib`