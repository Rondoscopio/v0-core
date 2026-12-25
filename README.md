# Rondoscópio Core

[![Projeto](https://img.shields.io/badge/Projeto-Rondosc%C3%B3pio-2563eb?style=for-the-badge&labelColor=0b1120)](https://github.com/Rondoscopio)
![Licença proposta](https://img.shields.io/badge/Licen%C3%A7a_proposta-AGPL--3.0--or--later-2563eb?style=for-the-badge&labelColor=0b1120&logo=gnu&logoColor=white)

![Arquitetura](https://img.shields.io/badge/Arquitetura-Mon%C3%B3lito_Modular-475569?style=flat-square&labelColor=0b1120)
![Status](https://img.shields.io/badge/Status-Em_Planejamento-b45309?style=flat-square&labelColor=0b1120)
[![Feito no 🇧🇷 Brasil](https://img.shields.io/badge/Feito%20no-%F0%9F%87%A7%F0%9F%87%B7%20Brasil-009440?style=flat-square&labelColor=0b1120)](https://pt.wikipedia.org/wiki/Brasil)

Núcleo da plataforma Rondoscópio, organizado como um monólito modular voltado à transparência pública, à fiscalização cidadã, à investigação de informações de interesse público, à preservação da memória documental e à produção de conhecimento de interesse coletivo.

O projeto reúne capacidades de coleta, monitoramento, catalogação, processamento, armazenamento, análise, preservação e disponibilização de informações em uma infraestrutura integrada, preservando as responsabilidades e as fronteiras de seus diferentes domínios.

## Propósito

Informações de interesse público encontram-se frequentemente dispersas entre diferentes sistemas, documentos, instituições, publicações e plataformas digitais. Sua disponibilidade pode ser temporária, seu acesso pode ser dificultado e sua relevância histórica pode não ser imediatamente reconhecida.

O projeto busca desenvolver mecanismos que permitam reunir, organizar, preservar, relacionar e analisar essas informações, contribuindo para a compreensão da realidade social, política, econômica e institucional, especialmente no contexto do estado de Rondônia.

Pretende fornecer instrumentos tecnológicos para o exercício da fiscalização cidadã, o controle social, a pesquisa, a atividade investigativa, a produção jornalística e a democratização do acesso à informação.

## Objetivos

- Monitorar sistematicamente fontes de informações de interesse público.
- Coletar e processar documentos, textos, fotografias, áudios, vídeos e dados estruturados.
- Catalogar e preservar registros documentais e históricos.
- Garantir a proveniência, a integridade e a rastreabilidade das informações coletadas.
- Acompanhar atos públicos, acontecimentos, instituições, organizações e relações de interesse coletivo.
- Cruzar informações provenientes de diferentes fontes.
- Identificar padrões, anomalias, inconsistências e possíveis conflitos de interesses.
- Desenvolver instrumentos de pesquisa, análise e exploração de informações.
- Produzir resultados verificáveis, contextualizados e fundamentados em evidências.
- Preservar acervos por meio de mecanismos de redundância, replicação e recuperação.
- Disponibilizar informações e funcionalidades para aplicações internas e públicas.
- Proteger informações restritas, dados pessoais, fontes e colaboradores.

## Arquitetura

O projeto será mantido em um monorepo, tendo como principal abordagem arquitetural o monólito modular.

Cada módulo será responsável por um domínio específico, encapsulando suas regras de negócio, operações, contratos e mecanismos de persistência. A integração entre módulos deverá ocorrer por meio de interfaces explícitas, evitando dependências indevidas entre suas implementações internas.

A arquitetura busca conciliar a simplicidade operacional de uma aplicação integrada com a organização, o isolamento e a extensibilidade proporcionados pela modularização.

São princípios arquiteturais do projeto:

- Separação de responsabilidades.
- Alta coesão e baixo acoplamento.
- Encapsulamento das regras de domínio.
- Comunicação por contratos explícitos.
- Interoperabilidade.
- Segurança e privacidade desde a concepção.
- Testabilidade e observabilidade.
- Extensibilidade e sustentabilidade técnica.

Componentes auxiliares, ferramentas de coleta, processos de processamento em segundo plano e softwares de preservação poderão ser executados separadamente quando suas características operacionais ou requisitos de segurança justificarem essa decisão, permanecendo organizados no mesmo repositório.

## Módulos

| Módulo | Responsabilidade |
|---|---|
| Amnésia | Coleta, monitoramento multimodal, catalogação e memória documental. |
| Córtex | Inteligência de dados, análise, investigação e correlação de informações. |
| Persona | Domínio em definição. |
| Academis | Domínio em definição. |
| Preservador | Preservação distribuída, replicação, redundância e recuperação de acervos. |

### Amnésia

Responsável pela coleta, pelo monitoramento e pela organização de informações provenientes de diferentes fontes.

Deverá acompanhar fontes públicas, captar conteúdos multimodais e preservar documentos, atas, publicações, fotografias, registros audiovisuais e demais materiais de interesse coletivo.

Cada coleta deverá manter informações sobre sua origem, datas disponíveis, circunstâncias da captura e mecanismos de verificação de integridade.

#### Captura e proveniência

Sempre que tecnicamente possível e juridicamente adequado, deverão ser preservados:

- Conteúdo original coletado.
- Endereço e identificação da fonte.
- Data de publicação ou produção.
- Data e horário da captura.
- Metadados disponíveis.
- Informações relevantes sobre a conexão HTTP e TLS.
- Certificados apresentados pelo servidor.
- Resumos criptográficos para verificação de integridade.
- Histórico de versões e transformações.

Os registros originais deverão permanecer distinguíveis dos materiais derivados de processos de transcrição, extração, classificação, reconhecimento, anotação ou interpretação.

A preservação desses elementos contribui para a verificabilidade dos registros, mas não constitui, isoladamente, garantia da autenticidade material das informações ou de sua validade probatória.

#### Eventos e acervo multimodal

O sistema deverá permitir a organização de eventos, pautas, locais, convidados, participantes, instituições, organizações e patrocinadores, associando essas informações aos respectivos registros documentais.

Convites, anúncios de presença, participações documentadas e demais formas de envolvimento deverão ser representados de maneira distinta.

Fotografias e vídeos poderão receber anotações relacionadas a pessoas, objetos, textos, símbolos e logotipos, respeitando o contexto, a procedência e as limitações legais aplicáveis.

A eventual adoção de tecnologias de detecção, agrupamento ou identificação facial dependerá de avaliação técnica, jurídica e de proteção de dados. A identificação biométrica deverá ser tratada separadamente da simples detecção de rostos, com revisão humana e acesso restrito quando cabível.

### Córtex

Responsável pelo processamento analítico, pela inteligência de dados e pelo desenvolvimento de instrumentos de investigação de informações de interesse público.

Deverá permitir o cruzamento de informações sobre pessoas, instituições, empresas, documentos, contratos, acontecimentos e demais entidades relevantes, contribuindo para a identificação de relações, padrões, inconsistências, anomalias e possíveis conflitos de interesses.

#### Métodos de análise

Poderão ser empregados diferentes métodos computacionais e estatísticos, incluindo:

- Consultas estruturadas.
- Análise estatística.
- Análise de grafos e relacionamentos.
- Análise temporal.
- Detecção de padrões e anomalias.
- Processamento de linguagem natural.
- Extração e relacionamento de entidades.
- Processamento de informações multimodais.
- Recuperação e classificação de informações.
- Aprendizado de máquina.

A adoção de ferramentas, modelos, algoritmos e técnicas dependerá de avaliação de sua adequação, confiabilidade, segurança e limitações metodológicas.

#### Contexto e relevância retrospectiva

Informações aparentemente irrelevantes no momento de sua coleta podem adquirir importância histórica ou investigativa posteriormente.

O sistema deverá permitir a análise de acontecimentos ao longo do tempo, considerando mudanças de posicionamento, relações institucionais, circunstâncias, sequências de eventos e explicações alternativas.

Coincidências temporais, proximidade entre pessoas, vínculos institucionais ou correlações estatísticas não deverão ser interpretados automaticamente como evidências de irregularidade.

#### Verificabilidade dos resultados

Os resultados analíticos deverão preservar referências às fontes, critérios utilizados, metodologia, contexto e limitações.

Informações documentadas, interpretações, hipóteses, indícios e conclusões deverão permanecer claramente distinguíveis.

Os resultados deverão admitir revisão, contestação e correção, preservando, quando pertinente e juridicamente adequado, o histórico de suas alterações.

### Persona

Módulo em estruturação, cujas responsabilidades, requisitos e fronteiras de domínio serão definidos em documentação específica.

### Academis

Módulo em estruturação, cujas responsabilidades, requisitos e fronteiras de domínio serão definidos em documentação específica.

### Preservador

Responsável pelo desenvolvimento de mecanismos de preservação distribuída, replicação, redundância e recuperação de informações.

A memória documental de uma iniciativa de fiscalização cidadã não deve depender exclusivamente de um único servidor, ambiente físico, fornecedor de infraestrutura ou responsável.

O módulo deverá permitir que colaboradores devidamente credenciados mantenham cópias independentes e verificáveis dos acervos e conjuntos de dados cuja replicação tenha sido autorizada.

#### Resiliência e continuidade

Os mecanismos de preservação buscarão reduzir os impactos decorrentes de:

- Falhas de hardware e software.
- Corrupção ou perda de dados.
- Incêndios, enchentes e outros desastres.
- Interrupções de energia e conectividade.
- Indisponibilidade de infraestrutura.
- Ataques cibernéticos.
- Sabotagem e tentativas indevidas de apagamento de informações.
- Intervenções abusivas ou arbitrárias que comprometam a continuidade dos acervos.

O projeto não se destina a impedir investigações legítimas, obstruir procedimentos legais ou descumprir decisões judiciais válidas.

#### Replicação e recuperação

A preservação deverá considerar a distribuição de cópias em ambientes independentes, mecanismos de verificação de integridade, histórico de versões e procedimentos periódicos de validação e restauração.

Os colaboradores poderão operar softwares responsáveis pela sincronização com os serviços da plataforma, sem receber acesso direto aos bancos de dados de produção.

O credenciamento deverá estabelecer relações de confiança criptográfica, incluindo mecanismos de autenticação, autorização, verificação de chaves públicas e certificados.

A autorização para replicar determinado conjunto de informações não deverá implicar, necessariamente, autorização para acessar seu conteúdo descriptografado.

## Segurança da informação

A segurança deverá constituir uma responsabilidade transversal aos diferentes módulos da plataforma.

A arquitetura proposta prevê mecanismos de proteção das informações durante sua transmissão, processamento, armazenamento, replicação e disponibilização.

### Proteção criptográfica

O armazenamento de informações deverá considerar a utilização de criptografia inclusive para registros classificados como públicos.

Entre os mecanismos previstos estão:

- Criptografia autenticada.
- Proteção individualizada de registros.
- Encapsulamento e proteção de chaves criptográficas.
- Rotação de chaves.
- Autenticação de serviços e colaboradores.
- Verificação criptográfica de integridade.
- Separação entre dados criptografados e materiais criptográficos de acesso.
- Utilização de dispositivos criptográficos físicos para operações sensíveis.

A definição dos mecanismos concretos dependerá de avaliação de riscos e requisitos de segurança.

### Classificação das informações

As informações deverão ser classificadas conforme sua natureza, finalidade e requisitos de proteção.

| Classificação | Descrição |
|---|---|
| Pública | Informações cuja divulgação tenha sido autorizada e seja juridicamente adequada. |
| Privada | Informações destinadas a atividades internas ou acessíveis mediante autorização. |
| Confidencial | Informações sensíveis sujeitas a controles adicionais de acesso, proteção e auditoria. |

O acesso a informações confidenciais deverá exigir autorização específica e poderá depender de mecanismos adicionais de autenticação e dispositivos criptográficos físicos.

As restrições de acesso deverão ser respeitadas também pelos processos de análise, geração de relatórios, exportação, replicação e disponibilização de informações derivadas.

### Privacidade e proteção de dados

A disponibilidade pública de determinada informação não implica autorização irrestrita para sua coleta, tratamento, armazenamento ou republicação.

O tratamento de dados deverá considerar sua finalidade, necessidade, proporcionalidade, interesse público, contexto e legislação aplicável.

O exercício de uma função pública amplia a possibilidade de escrutínio sobre os atos relacionados a essa função, mas não elimina o direito individual à privacidade.

Informações relacionadas a fontes, denunciantes, colaboradores, pessoas vulneráveis e evidências sensíveis deverão receber proteção compatível com os riscos envolvidos.

## Memória documental

A preservação de informações deverá considerar seu valor histórico, documental, social e investigativo.

O sistema buscará manter registros originais, versões anteriores e informações sobre sua proveniência, evitando a eliminação arbitrária de materiais relevantes.

A retenção, a restrição de acesso, a anonimização, a correção e a eliminação de informações deverão observar critérios documentados, obrigações legais, proteção de dados pessoais e direitos das pessoas envolvidas.

O objetivo é preservar a memória coletiva de maneira responsável, sem transformar a preservação em justificativa para a retenção indiscriminada de informações pessoais.

## Responsabilidade investigativa

A plataforma deverá distinguir claramente fatos documentados, declarações, alegações, hipóteses, correlações, interpretações e conclusões.

A identificação automatizada de padrões ou relações não substitui a análise contextual, a revisão humana, a verificação independente e o rigor metodológico.

A produção de conhecimento deverá considerar:

- Qualidade e confiabilidade das fontes.
- Contexto histórico e circunstancial.
- Limitações dos dados disponíveis.
- Possibilidade de erros e vieses.
- Existência de explicações alternativas.
- Presunção de inocência.
- Direito à contestação e à correção.
- Proteção de fontes e pessoas vulneráveis.

Nenhuma pessoa ou instituição deverá ser considerada responsável por irregularidades exclusivamente com base em inferências automatizadas, associações ou correlações estatísticas.

## Integração com outras aplicações

O projeto constituirá a base tecnológica para as demais aplicações do ecossistema.

Suas funcionalidades poderão ser disponibilizadas por meio de APIs, interfaces de integração e outros mecanismos de comunicação destinados a aplicações internas e externas.

Entre as possibilidades de integração estão:

- Portais institucionais.
- Portais de publicações jornalísticas e editoriais.
- Plataformas de transparência e exploração de dados.
- Ferramentas de consulta a documentos e acervos.
- Observatórios e painéis de indicadores.
- Ferramentas de visualização de relacionamentos e acontecimentos.
- Canais de recebimento de denúncias e contribuições.
- Aplicações administrativas e investigativas.
- Softwares de coleta e preservação.

As interfaces públicas deverão disponibilizar exclusivamente informações autorizadas, respeitando as classificações, as restrições de acesso e as políticas de proteção de dados.

## Princípios

O desenvolvimento e a operação da plataforma serão orientados pelos seguintes princípios:

- Transparência pública.
- Fiscalização e participação cidadã.
- Interesse coletivo.
- Liberdade de informação.
- Preservação da memória documental.
- Democratização do conhecimento.
- Rigor científico e metodológico.
- Responsabilidade investigativa.
- Verificabilidade e rastreabilidade.
- Proteção de dados pessoais.
- Segurança da informação.
- Independência tecnológica.
- Resiliência e continuidade.
- Respeito aos direitos fundamentais.

## Escopo do repositório

Este repositório destina-se ao armazenamento e ao desenvolvimento de:

- Código-fonte.
- Documentação técnica e arquitetural.
- Especificações e contratos.
- Testes automatizados.
- Ferramentas e utilitários.
- Scripts de desenvolvimento e automação.
- Configurações de exemplo.
- Estudos e avaliações tecnológicas.

Não deverão ser armazenados neste repositório bancos de dados reais, cópias de acervos, denúncias, evidências confidenciais, credenciais, chaves privadas, segredos de infraestrutura ou informações pessoais cuja publicação não tenha sido autorizada.

## Estado do projeto

**Projeto em planejamento e estruturação.**

As funcionalidades, os protocolos, os mecanismos de segurança, as integrações e a infraestrutura descritos neste documento representam objetivos e requisitos previstos, não necessariamente recursos implementados ou disponíveis em produção.

A arquitetura e as decisões tecnológicas poderão evoluir conforme o desenvolvimento, a avaliação de riscos, a pesquisa e a validação dos requisitos.

## Licença

Licença proposta: **GNU Affero General Public License, versão 3 ou posterior (AGPL-3.0-or-later)**.

[![GNU AGPLv3](https://www.gnu.org/graphics/agplv3-155x51.png)](https://www.gnu.org/licenses/agpl-3.0.html)

A definição formal da licença será estabelecida no arquivo LICENSE deste repositório, observando as licenças dos componentes incorporados.

A proposta é permitir que o software seja utilizado, estudado, modificado e redistribuído, preservando as liberdades concedidas aos seus usuários, inclusive no contexto de aplicações disponibilizadas por meio de redes.

---
