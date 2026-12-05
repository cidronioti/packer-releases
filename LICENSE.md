# Packer License (freeware)

Version 1.0, December 2026. _Versão em português: [LICENSE.pt-BR.md](LICENSE.pt-BR.md) (prevails in case of conflict)._

> **Beta release.** This license will undergo legal review before the stable release.

This license is an agreement between you (an individual or a legal entity, the **"User"**) and CIDRONIO DE OLIVEIRA DA SILVA DESENVOLVIMENTO DE SOFTWARE LTDA, 66.259.762/0001-15, cidronioti@gmail.com (the **"Licensor"**), who holds the rights to Packer. By installing, copying or using the Software you accept these terms. If you do not accept them, do not use the Software.

## 1. Definitions

- **"Software":** Packer in executable form and its documentation. This includes the command line (`packer`), Packer Studio, the **Runtime** and the updates the Licensor distributes under this license. It does not include the Open Components.
- **"Runtime":** the executables the Software puts inside every installer it generates: the `packer-setup-stub.exe` stub, in its architecture variants, and the uninstaller derived from it.
- **"Generated Installer":** an installer or uninstaller produced by the Software from a User's project. It includes the Runtime, the User's files and the chosen theme.
- **"Open Components":** the theme SDK (`@packer/theme-sdk`) and the official themes (Classic Modern, Aurora and Illustrated). They are distributed under the MIT license (section 6), not under this one.

## 2. What this license allows

The Licensor grants the User a free, non-exclusive, worldwide, perpetual and non-transferable (except as set out in section 3) license to:

1. install and use the Software for any purpose, **including commercial use**, on any number of computers, by any number of people in the User's organization, including on continuous integration servers and build images;
2. make unmodified copies of the Software for internal use, such as backups, internal mirrors or CI images.

The Software is free of charge. The Licensor charges nothing for the license or for Generated Installers.

## 3. Generated Installers

1. **They are yours.** Generated Installers and everything the User puts in them belong to the User (or to whomever the User designates). The Licensor claims no rights to them.
2. **Free distribution.** The User may distribute Generated Installers in any way, free of charge or for a fee, to any number of people, without royalties and without asking for permission. To that end, the Licensor grants the User the right to reproduce and distribute the Runtime, **only as part of a Generated Installer**.
3. **No attribution required.** Packer need not be mentioned. The Classic Modern theme shows the line "Installer made with Packer", which may be kept or removed.
4. **Whoever receives the installer** (the end user) may run it and use the uninstaller it installs. This license imposes no other obligation on them. The User may not offer warranties or support for the Runtime on the Licensor's behalf.
5. The User alone is responsible for the content and effects of their Generated Installers, including the scripts, the files they install and the third-party licenses of those files.

## 4. What this license does not allow

Except where the law expressly allows it notwithstanding this restriction, the User may not:

1. modify, adapt, translate or create derivative works of the Software. The User's projects (`packer.toml`), scripts and themes are not derivative works of the Software;
2. decompile, disassemble or reverse engineer the Software, except within the limits of article 6 of Brazilian Law No. 9,609/1998 or equivalent applicable law;
3. distribute, sell, rent, lend or sublicense the Software or the Runtime apart from a Generated Installer. To point others to the Software, use the official download link;
4. remove or change the copyright and license notices of the Software;
5. use the Software to create installers meant to install malicious software or to mislead the end user about what will be installed.

## 5. Third-party components

The Software includes third-party libraries under their own permissive licenses (MIT, Apache-2.0, BSD, MPL-2.0 and others). Those licenses apply to the respective components and prevail over this one as far as those components are concerned. Their list and texts accompany the Software.

## 6. Open Components (MIT license)

The theme SDK and the official themes are distributed under the MIT license, whose text is in each one's `LICENSE` file. The User may copy, modify and distribute them under the MIT terms, for example to create and sell their own themes. The MIT license applies only to these components and does not extend to the rest of the Software.

## 7. Ownership and trademarks

The Software is licensed, not sold. The Licensor keeps all rights to the Software that this license does not expressly grant. The name "Packer" and its logo are not licensed, except to state truthfully that an installer was made with Packer or is compatible with it.

## 8. Data

The Software does not collect personal data, does not send telemetry and does not check for updates on its own. It only uses the network when the User configures it to: web installer downloads, prerequisites and code signing services. In those cases it accesses only the addresses the User defined.

## 9. Updates and changes to this license

The Licensor may release new versions of the Software under other terms, including a paid edition or an open source license. Each version remains governed by the license it was distributed with. A change of terms never affects Generated Installers already produced.

## 10. No warranty

The Software is provided **"as is"**, without warranty of any kind, express or implied, including fitness for a particular purpose, absence of errors or uninterrupted operation. The User should test Generated Installers before distributing them.

## 11. Limitation of liability

To the maximum extent permitted by law, the Licensor is not liable for indirect, incidental, special or consequential damages, nor for lost profits, data loss or business interruption arising from the use of, or inability to use, the Software or Generated Installers, even if advised of their possibility. Since the Software is free, the Licensor's total liability, where the law does not allow it to be excluded, is limited to BRL 100.00 (one hundred Brazilian reais). This section does not restrict rights the law grants the User that cannot be waived by contract.

## 12. Termination

This license ends automatically if the User breaches any of its terms. The User must then stop using the Software and delete their copies. Generated Installers distributed before termination may still be used by end users, except those that violated item 4.5.

## 13. Governing law and venue

This license is governed by the laws of the Federative Republic of Brazil. The courts of João Pessoa, Paraíba are chosen to settle any dispute arising from it, except where the law grants the User the courts of their domicile.

## 14. Language

This license exists in Portuguese and English. In case of conflict, the Portuguese version prevails.
