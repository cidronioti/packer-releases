# Packer

Instaladores modernos para Windows, a partir de um arquivo `packer.toml`. Gratuito, inclusive para uso comercial.

- **Interface em HTML:** os instaladores usam temas que rodam no WebView2 (Classic Modern, Aurora e Illustrated), com modo claro e escuro, 10 idiomas e acessibilidade.
- **Recursos de instalador completo:** arquivos, atalhos, registro, INI, associações de arquivo, componentes e tarefas, scripts, modo silencioso, instalação por usuário ou para todos, ARM64, instalador web, pré-requisitos (VC++, .NET e WebView2) e assinatura de código.
- **Vindo do Inno Setup:** `packer import setup.iss` converte o script.
- **Packer Studio:** uma IDE para editar o projeto, ver o tema ao vivo e compilar.

> **Versão beta.** Teste os instaladores gerados antes de distribuí-los, e relate problemas em [Issues](../../issues).

## Download

Na página de [Releases](../../releases):

| Arquivo | O que é |
|---|---|
| `PackerStudio-<versão>-setup.exe` | **Recomendado.** O Studio e o comando `packer` (marque "Adicionar o comando packer ao PATH"). Instala sem pedir administrador. |
| `packer-<versão>-x86_64-pc-windows-msvc.zip` | Só o comando `packer`, para CI. Ponha ao lado dele o `packer-setup-stub-<versão>-x64.exe` renomeado para `packer-setup-stub.exe`, ou aponte a variável `PACKER_STUB` para o stub. |
| `packer-<versão>-…-linux-gnu.tar.gz`, `…-apple-darwin.tar.gz` | O comando `packer` para gerar instaladores Windows em Linux e macOS (com o stub, como acima). |
| `packer-setup-stub-<versão>-x64.exe`, `…-arm64.exe` | O runtime que vai dentro de cada instalador. |
| `SHA256SUMS.txt` | Os SHA-256 de todos os arquivos. |

O Packer Studio e os instaladores precisam do WebView2, que já vem no Windows 11 e nas versões atualizadas do Windows 10.

## Primeiros passos

```sh
packer init meu-app        # cria meu-app/packer.toml
# edite o packer.toml: nome, versão e os arquivos do app
packer build meu-app       # gera meu-app/dist/setup.exe
```

No Studio: **Novo projeto** abre um assistente que gera o mesmo `packer.toml`.

## SmartScreen e antivírus

Um instalador sem assinatura digital mostra o aviso "O Windows protegeu o computador" até ganhar reputação, e alguns antivírus desconfiam de instaladores novos. Para distribuir aos seus usuários, assine com `[signing]` no `packer.toml`. A senha do certificado vai na variável `PACKER_SIGN_PASSWORD`, nunca no arquivo.

## Licença

O Packer é gratuito e de código fechado: veja [LICENSE.pt-BR.md](LICENSE.pt-BR.md) (prevalece) ou [LICENSE.md](LICENSE.md). Você pode usá-lo para qualquer fim, inclusive comercial, e distribuir ou vender os instaladores gerados sem royalties. O SDK de temas e os temas oficiais são MIT.

O Packer não coleta dados nem envia telemetria.

---

## English

**Packer** builds modern Windows installers from a `packer.toml` file: HTML themes running on WebView2, the features of a full installer and an IDE, Packer Studio. It is free, including for commercial use, and closed source. Installers you build are yours to distribute or sell with no royalties ([LICENSE.md](LICENSE.md)). Download `PackerStudio-<version>-setup.exe` from [Releases](../../releases). This is a **beta**: test your installers before shipping them, and report problems in [Issues](../../issues).
