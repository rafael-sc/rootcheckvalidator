# Política de Privacidade — Validador de Root

**Última atualização:** 4 de dezembro de 2025  
**App:** Validador de Root (`com.rafao.rootcheckvalidator`)  
**Contato:** [SEU_EMAIL@example.com] — substitua antes de publicar a URL na Google Play.

---

## Resumo

O Validador de Root é uma **ferramenta para desenvolvedores e QA** para executar um **SDK de detecção de root embutido** no seu aparelho.  
**Não operamos servidores que coletam dados deste app.** Os resultados do scan **não são salvos** pelo app e **não são enviados** para nós.

---

## 1. Quem somos

Esta política descreve como o aplicativo Validador de Root (“o App”) trata informações.  
O App é publicado por **[Seu nome ou organização]** para teste e validação do comportamento de detecção de root.

---

## 2. Informações que o App processa

### 2.1 O que você fornece

O App **não** exige cadastro, login, nome, e-mail ou outros dados digitados por você. Não há contas de usuário.

### 2.2 O que o App lê no dispositivo (somente no aparelho)

Ao tocar em **Executar scan**, o motor de detecção embutido pode inspecionar indicadores no dispositivo para avaliar se ele pode estar comprometido. Isso pode incluir, conforme a versão do SDK e o aparelho:

- Propriedades do sistema e informações de build  
- Se determinados pacotes (incluindo apps conhecidos relacionados a root) estão instalados, conforme as regras de visibilidade de pacotes do Android  
- Sinais de filesystem, processo e attestation de hardware implementados pela biblioteca nativa  
- Outras checagens de integridade feitas **localmente** pelo SDK de detecção de root embutido  

Esse processamento ocorre **no seu aparelho** para gerar o resultado exibido na tela.

### 2.3 O que o App armazena

- O App **não** grava resultados do scan em disco, banco de dados ou preferências compartilhadas.  
- Os resultados existem **apenas na memória** enquanto você usa o App e são descartados quando o processo encerra.  
- O App **não** inclui SDKs de analytics, publicidade ou relatório de crash que enviem dados ao desenvolvedor.

### 2.4 Rede

O manifesto do Validador de Root **não solicita permissão de Internet** para os componentes próprios do app. O App foi concebido para executar scans **sem transmitir resultados** a servidores operados pelo desenvolvedor.

*(A conectividade do aparelho ainda pode ser usada pelo sistema operacional ou Google Play Services, independentemente deste App.)*

---

## 3. Como usamos as informações

**Não** coletamos nem usamos dados pessoais deste App porque **não recebemos** dados de scan ou relatórios do dispositivo em nossos servidores.  
O processamento no aparelho serve apenas para **exibir** os resultados do scan para você no mesmo dispositivo.

---

## 4. Compartilhamento com terceiros

**Não** vendemos, alugamos nem compartilhamos resultados de scan ou dados pessoais deste App com terceiros, porque **não coletamos** esses dados em nossos sistemas.

O App incorpora bibliotecas de código aberto e proprietárias (AndroidX, Kotlin, Koin e o SDK de detecção de root) que rodam **no seu aparelho** como parte do scan. Por padrão, elas não enviam a saída do scan ao autor do App.

---

## 5. Crianças

O App destina-se a **desenvolvedores e profissionais de QA**, não a crianças. Não coletamos intencionalmente informações pessoais de crianças por meio deste App.

---

## 6. Segurança

O processamento do scan é local. Como os resultados não são persistidos pelo App, não há base de dados do desenvolvedor com seus scans. Ainda assim, proteja o acesso físico ao aparelho se os resultados forem sensíveis no seu ambiente.

---

## 7. Seus direitos

Como não mantemos dados pessoais coletados por este App em nossos servidores, não há dados nossos para acessar, corrigir ou excluir. Você pode desinstalar o App a qualquer momento.

Se acreditar que o App processa dados de forma não descrita aqui, entre em contato: **[SEU_EMAIL@example.com]**.

---

## 8. Backup do Android

O App pode declarar suporte a backup do Android, mas **não armazena** histórico de scan nem conteúdo do usuário para backup. O comportamento de backup do aparelho é controlado pela Google e pelas configurações do sistema.

---

## 9. Google Play

A distribuição pela Google Play está sujeita à [Política de Privacidade da Google](https://policies.google.com/privacy). A Google pode processar dados relacionados a downloads, atualizações e serviços da loja, de forma independente do autor deste App.

---

## 10. Alterações

Podemos atualizar esta política para refletir mudanças no App ou exigências legais. A data de “Última atualização” no topo será alterada. O uso continuado após uma atualização significa que você aceita a política revisada.

---

## 11. Contato

**[Seu nome ou organização]**  
E-mail: **[SEU_EMAIL@example.com]**