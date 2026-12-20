# Trilha N2

App de estudos para quem está se preparando para uma vaga de Suporte Técnico N2. Organiza a trilha de estudos em 9 etapas e 50 tópicos, do currículo até a entrevista, e permite que duas pessoas estudem lado a lado vendo o progresso uma da outra em tempo real.

![Demonstração da Trilha N2](docs/demo.gif)

> Os dados das imagens são de exemplo, criados só para a demonstração.

## O problema que resolve

Estudar para uma vaga nova tem muita coisa solta: o que já estudei, o que falta, onde salvei aquele link, aquela anotação. A Trilha N2 junta tudo num lugar só, por etapa, e deixa o progresso visível para os dois estudantes se motivarem.

## O que ele faz

- **Trilha em 9 etapas** (currículo, LinkedIn, fundamentos de suporte, ferramentas, banco de dados e SQL, infraestrutura, inglês técnico e entrevista) com checklist por tópico.
- **Página inicial** com o progresso de cada pessoa e o progresso conjunto.
- **Área de cada pessoa** com Trilha, Anotações, Imagens, Projetos e Links, ligados à etapa que estão estudando.
- **Sincronização em tempo real** entre os computadores, com fila local: sem internet nada se perde, e tudo sobe quando a conexão volta.
- **Backup** exportável e importável.
- **Instaladores** para Windows, Mac e Linux, publicados automaticamente a cada versão.

## Telas

| Início | Trilha |
|---|---|
| ![Início](docs/home.png) | ![Trilha](docs/trilha_raul.png) |

| Anotações | Projetos |
|---|---|
| ![Anotações](docs/anotacoes.png) | ![Projetos](docs/projetos.png) |

## Tecnologias

- **Electron** (app de desktop multiplataforma)
- **JavaScript puro**, HTML e CSS, sem framework
- **Supabase** (PostgreSQL com Realtime) para a sincronização
- **electron-builder** e **GitHub Actions** para gerar os instaladores a cada tag

## Sobre a chave do Supabase no código

O arquivo `src/sync.js` contém a URL do projeto e uma chave `sb_publishable_...`. Essa chave é pública por design: ela só tem as permissões liberadas pelas regras de segurança (RLS) do banco e é feita para ficar no cliente. Nenhuma chave secreta (`service_role`) é usada ou deve ser colocada aqui.

## Baixar e instalar

Vá em **Releases** aqui no GitHub e baixe o arquivo do seu sistema:

| Sistema | Arquivo |
|---|---|
| Windows | `Trilha-N2-x.x.x-win-x64.exe` |
| Mac | `Trilha-N2-x.x.x-mac-universal.dmg` |
| Linux | `Trilha-N2-x.x.x-linux-x86_64.AppImage` ou `.deb` |

No Windows é só abrir o .exe, clicar em Avançar e pronto: o atalho aparece na área de trabalho e no menu Iniciar. Como o app não tem assinatura digital paga, o Windows pode mostrar a tela "O Windows protegeu o computador". Clique em **Mais informações** e depois em **Executar assim mesmo**.

No Mac, abra o .dmg e arraste o app para Aplicativos. Na primeira vez, clique com o botão direito no app e escolha **Abrir**.

## Onde ficam os dados

Tudo fica salvo no próprio computador, inclusive as imagens. Atualizar o app não apaga nada. Para levar os dados para outro computador, use **Exportar backup** no menu lateral e depois **Importar backup** no outro.

## Para quem mantém o projeto

Rodar em modo de desenvolvimento (precisa do Node.js instalado):

```
npm install
npm start
```

Publicar uma nova versão com instaladores para Windows, Mac e Linux:

1. Mude o número em `"version"` no `package.json` (ex: 1.0.1)
2. Envie para o GitHub e crie uma tag com o mesmo número:
```
git add .
git commit -m "versão 1.0.1"
git tag v1.0.1
git push && git push --tags
```
3. Em poucos minutos a aba **Actions** gera os instaladores e eles aparecem sozinhos em **Releases**.
