# Licença de uso do Packer (freeware)

Versão 1.0, dezembro de 2026. _English version: [LICENSE.md](LICENSE.md)._

> **Versão beta.** Antes da versão estável, esta licença passará por revisão jurídica.

Esta licença é um acordo entre você (pessoa física ou jurídica, o **"Usuário"**) e CIDRONIO DE OLIVEIRA DA SILVA DESENVOLVIMENTO DE SOFTWARE LTDA, 66.259.762/0001-15, cidronioti@gmail.com (o **"Licenciante"**), titular dos direitos sobre o Packer. Ao instalar, copiar ou usar o Software, você aceita estes termos. Se não os aceitar, não use o Software.

## 1. Definições

- **"Software":** o Packer em forma executável, com a documentação. Inclui a linha de comando (`packer`), o Packer Studio, o **Runtime** e as atualizações que o Licenciante distribuir sob esta licença. Os Componentes Abertos não fazem parte dele.
- **"Runtime":** os executáveis que o Software põe dentro de cada instalador que gera: o stub `packer-setup-stub.exe`, nas suas variantes de arquitetura, e o desinstalador derivado dele.
- **"Instalador Gerado":** um instalador ou desinstalador produzido pelo Software a partir de um projeto do Usuário. Inclui o Runtime, os arquivos do Usuário e o tema escolhido.
- **"Componentes Abertos":** o SDK de temas (`@packer/theme-sdk`) e os temas oficiais (Classic Modern, Aurora e Illustrated). São distribuídos sob a licença MIT (seção 6), não sob esta.

## 2. O que esta licença permite

O Licenciante concede ao Usuário uma licença gratuita, não exclusiva, mundial, por prazo indeterminado e intransferível (exceto pela seção 3) para:

1. instalar e usar o Software para qualquer finalidade, **inclusive comercial**, em qualquer número de computadores, por qualquer número de pessoas da sua organização, inclusive em servidores de integração contínua e imagens de build;
2. fazer cópias do Software sem modificações para uso interno, como cópia de segurança, espelho interno ou imagem de CI.

O Software é gratuito. O Licenciante não cobra pela licença nem pelos Instaladores Gerados.

## 3. Instaladores Gerados

1. **São seus.** Os Instaladores Gerados e tudo o que o Usuário põe neles pertencem ao Usuário (ou a quem ele indicar). O Licenciante não reivindica nenhum direito sobre eles.
2. **Distribuição livre.** O Usuário pode distribuir os Instaladores Gerados como quiser, de graça ou pagos, a qualquer número de pessoas, sem royalties e sem pedir autorização. Para isso, o Licenciante concede ao Usuário o direito de reproduzir e distribuir o Runtime, **somente como parte de um Instalador Gerado**.
3. **Sem atribuição obrigatória.** Não é preciso mencionar o Packer. O tema Classic Modern traz a linha "Instalador criado com Packer", que pode ser mantida ou removida.
4. **Quem recebe o instalador** (o usuário final) pode executá-lo e usar o desinstalador que ele instala. Esta licença não lhe impõe nenhuma outra obrigação. O Usuário não pode oferecer, em nome do Licenciante, garantias ou suporte sobre o Runtime.
5. O Usuário é o único responsável pelo conteúdo e pelo efeito dos seus Instaladores Gerados, inclusive pelos scripts, pelos arquivos que eles instalam e pelas licenças de terceiros desses arquivos.

## 4. O que esta licença não permite

Exceto quando a lei permitir expressamente, mesmo havendo esta restrição, o Usuário não pode:

1. modificar, adaptar, traduzir ou criar obras derivadas do Software. Os projetos (`packer.toml`), os scripts e os temas do Usuário não são obras derivadas do Software;
2. descompilar, desmontar ou fazer engenharia reversa do Software, salvo nos limites do art. 6º da Lei nº 9.609/1998 ou de lei equivalente aplicável;
3. distribuir, vender, alugar, emprestar ou sublicenciar o Software ou o Runtime separados de um Instalador Gerado. Para indicar o Software a terceiros, use o link de download oficial;
4. remover ou alterar os avisos de direitos autorais e de licença do Software;
5. usar o Software para criar instaladores destinados a instalar software malicioso ou a enganar o usuário final sobre o que será instalado.

## 5. Componentes de terceiros

O Software inclui bibliotecas de terceiros sob licenças próprias e permissivas (MIT, Apache-2.0, BSD, MPL-2.0 e outras). Essas licenças valem para os respectivos componentes e prevalecem sobre esta no que tratarem deles. A lista e os textos acompanham o Software.

## 6. Componentes Abertos (licença MIT)

O SDK de temas e os temas oficiais são distribuídos sob a licença MIT, cujo texto está no arquivo `LICENSE` de cada um. O Usuário pode copiá-los, modificá-los e distribuí-los nos termos da MIT, por exemplo para criar e vender temas próprios. A licença MIT vale só para esses componentes e não se estende ao restante do Software.

## 7. Propriedade e marcas

O Software é licenciado, não vendido. O Licenciante mantém todos os direitos sobre o Software que esta licença não concede expressamente. O nome "Packer" e o logotipo não são licenciados, exceto para dizer, de forma verdadeira, que um instalador foi criado com o Packer ou é compatível com ele.

## 8. Dados

O Software não coleta dados pessoais, não envia telemetria e não verifica atualizações por conta própria. Ele só acessa a rede quando o Usuário configura isso: downloads do instalador web, pré-requisitos e serviços de assinatura de código. Nesses casos, acessa apenas os endereços que o próprio Usuário definiu.

## 9. Atualizações e mudanças nesta licença

O Licenciante pode lançar novas versões do Software com outros termos, inclusive uma edição paga ou uma licença de código aberto. Cada versão continua regida pela licença com que foi distribuída. Uma mudança de termos nunca afeta os Instaladores Gerados já produzidos.

## 10. Ausência de garantia

O Software é fornecido **"no estado em que se encontra"**, sem garantia de nenhum tipo, expressa ou implícita, inclusive de adequação a um fim específico, ausência de erros ou funcionamento ininterrupto. O Usuário deve testar os Instaladores Gerados antes de distribuí-los.

## 11. Limitação de responsabilidade

Na máxima extensão permitida pela lei, o Licenciante não responde por danos indiretos, incidentais, especiais ou consequentes, nem por lucros cessantes, perda de dados ou interrupção de negócios decorrentes do uso ou da impossibilidade de uso do Software ou dos Instaladores Gerados, mesmo que avisado da possibilidade. Como o Software é gratuito, a responsabilidade total do Licenciante, quando a lei não permitir excluí-la, fica limitada a R$ 100,00 (cem reais). Esta seção não restringe direitos que a lei garanta ao Usuário e que não possam ser afastados por contrato.

## 12. Rescisão

Esta licença termina automaticamente se o Usuário descumprir qualquer de seus termos. Nesse caso, o Usuário deve deixar de usar o Software e apagar as cópias. Os Instaladores Gerados já distribuídos antes da rescisão continuam podendo ser usados pelos usuários finais, salvo os que violaram o item 4.5.

## 13. Lei aplicável e foro

Esta licença é regida pelas leis da República Federativa do Brasil. Fica eleito o foro da comarca de João Pessoa/PB para resolver qualquer questão dela decorrente, ressalvados os casos em que a lei garanta ao Usuário o foro do seu domicílio.

## 14. Idioma

Esta licença existe em português e em inglês. Em caso de divergência, prevalece a versão em português.
