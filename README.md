# SOFT+ Suporte Remoto

Programa de acesso remoto usado pela equipe SOFT+ nos atendimentos da Central SOFT+ (Chamados > Suporte remoto).

- É o **RustDesk 1.5.5** (https://github.com/rustdesk/rustdesk), código aberto sob a licença **AGPL-3.0** (arquivo `LICENCE`), com a marca SOFT+.
- Mudanças em relação ao original (todas neste repositório, como a licença exige):
  - nome do aplicativo `SOFTplus-Suporte` (`libs/hbb_common/src/config.rs`, `flutter/windows/runner/main.cpp`) e nome/descrição do arquivo (`flutter/windows/runner/Runner.rc`);
  - ícones SOFT+ (`res/*.png`, `res/*.ico`, `flutter/windows/runner/resources/app_icon.ico`, `flutter/assets/icon.svg`);
  - `libs/hbb_common` copiado para cá (era submódulo) para levar a troca de nome;
  - montagem só para Windows x64 em `.github/workflows/flutter-build.yml` (Actions > "SOFT+ Suporte Remoto (Windows)" > Run workflow), que publica `SOFTplus-Suporte-Remoto.exe` em Releases (desmarcando `upload-artifact`, só monta e testa, sem publicar);
  - peças do `Cargo.lock` com falha conhecida atualizadas em 01/01/2027 (crossbeam-channel, idna/url e rand), sem passar do Rust 1.75 que a montagem usa.
- Endereço fixo para baixar a versão mais nova:
  https://github.com/Kennedyd1988/softplus-suporte-remoto/releases/latest/download/SOFTplus-Suporte-Remoto.exe
- Conexão: servidor público do RustDesk (por enquanto). Ninguém entra sem a pessoa clicar em "Aceitar".

O README original do RustDesk está em `README-RustDesk.md`.
