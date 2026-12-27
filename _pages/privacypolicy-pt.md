---
layout: post
title: Política de privacidade
permalink: /pt/privacy/
lang: pt
---

# {{ site.app_name }}
# Política de privacidade

Última atualização: 27 de dezembro de 2026

## Sobre

{{ site.app_name }} é um app iOS para ciclismo, em ambientes internos e ao ar livre. Ele funciona com dispositivos Bluetooth (frequência cardíaca, cadência e smart trainer) e oferece treinos estruturados, percursos GPX, o modo Passeio pixel e um histórico de sessões.

## Aviso

Este app não é um aplicativo oficial da Zwift, Strava ou de fabricantes de trainer/sensor.  
É uma ferramenta de treino independente.

## Dados que usamos

{{ site.app_name }} pode acessar os seguintes dados para fornecer seus recursos:

- Dados Bluetooth de dispositivos pareados (frequência cardíaca, cadência, potência, velocidade)
- Dados de treino e sessão (duração, métricas, histórico)
- Configurações opcionais de perfil (peso, FTP)
- Localização, opcional (somente se você permitir)
- Dados do Apple Saúde, opcionais (somente se você permitir)
- Conexão com a conta Strava, opcional (somente se você ativar)
- Notificações locais, opcionais (somente se você permitir)

### Localização

- **Por quê:** para criar percursos GPX, mostrar e gravar seus passeios ao ar livre e, se você escolher, adaptar o modo Passeio pixel ao tempo lá fora.
- **Quando:** enquanto você usa o app. Durante um passeio ao ar livre, o registro pode continuar quando o app está em segundo plano.
- **Para onde vão esses dados:** as localizações de um passeio são salvas com a sessão, no seu dispositivo. Elas são incluídas nos arquivos enviados ao Strava ou que você exporta. Os serviços que recebem uma localização ou pontos de um percurso estão listados em "Serviços de terceiros".
- **Como evitar:** não permita o acesso à localização, ou remova-o depois nos ajustes do iPhone.

### Apple Saúde

- **Quais dados:** o app pede para ler e gravar treinos, energia ativa, distância de bicicleta, frequência cardíaca e potência, cadência e velocidade no ciclismo.
- **Por quê:** para mostrar e salvar suas sessões de ciclismo. O Apple Watch pode fornecer sua frequência cardíaca durante uma sessão.
- **Quando:** somente se você permitir.
- **Como evitar:** não permita o acesso ao Apple Saúde, ou remova-o depois nos ajustes do iPhone.

## Como os dados são armazenados

- Arquivos de treino e sessão são armazenados localmente no seu dispositivo.
- Treinos importados ou criados são armazenados localmente.
- As localizações de um passeio ao ar livre são armazenadas localmente, com a sessão.
- Os resultados do modo Passeio pixel (robô) são armazenados localmente, com a sessão. Eles não são enviados ao Strava.
- Se você usa o tempo lá de fora no Passeio pixel, o último tempo recebido e seu horário são armazenados localmente, sem a sua localização.
- Se você conectar o Strava, os arquivos de sessão podem ser enviados ao Strava pela sua conta.
- Não vendemos dados pessoais.

## Permissões

Dependendo dos recursos que você usa, o app pode solicitar:

- Permissão de Bluetooth (descoberta de dispositivos e métricas ao vivo)
- Permissão de localização, durante o uso do app (criação de percursos, passeios ao ar livre e tempo lá de fora no Passeio pixel)
- Permissão do Apple Saúde (leitura e gravação das suas sessões)
- Permissão de notificações (alertas de mudança de bloco do treino)
- Acesso a arquivos (import/export de treinos `.zwo`)

## Compras no app e assinaturas

Duas sessões completas de treino estão disponíveis gratuitamente.

Depois disso, é possível desbloquear a versão Premium com sessões ilimitadas por meio de:

- uma assinatura mensal
- uma assinatura anual

Também é possível comprar a opção Lifetime para sessões ilimitadas para sempre (pagamento único).

## Serviços de terceiros

### Strava (opcional)

- **Quais dados:** seus arquivos de sessão, com as localizações dos seus passeios ao ar livre.
- **Por quê:** para adicionar suas sessões à sua conta Strava.
- **Quando:** somente se você conectar sua conta e depois sincronizar uma sessão ou ativar o envio automático.
- **Como evitar:** não conecte o Strava, ou não sincronize suas sessões e deixe o envio automático desativado.
- **Links:** [API do Strava](https://developers.strava.com), [Privacidade do Strava](https://www.strava.com/legal/privacy)

### Apple Weather (opcional, desativado por padrão)

- **Quais dados:** sua localização aproximada, arredondada para cerca de 5 km antes de ser enviada à Apple.
- **Por quê:** para mostrar o tempo lá de fora no Passeio pixel.
- **Quando:** somente no Passeio pixel, e somente se você escolher o tempo "Como lá fora". O app envia no máximo uma solicitação a cada 30 minutos. Se uma solicitação falhar, ele tenta de novo após 5 minutos.
- **Como evitar:** mantenha outro ajuste de tempo. Sem permissão de localização, o Passeio pixel funciona com um tempo clássico.
- **Bom saber:** a opção "Real" da hora do dia calcula o nascer e o pôr do sol no seu dispositivo. Ela não envia nada.
- **Links:** [Fontes dos dados de tempo](https://weatherkit.apple.com/legal-attribution.html), [Privacidade da Apple](https://www.apple.com/legal/privacy/)

### Apple Mapas

- **Quais dados:** suas buscas de lugares e pontos do seu percurso.
- **Por quê:** para encontrar lugares, calcular rotas e descobrir o país de um percurso.
- **Quando:** quando você busca um lugar, cria um percurso ou importa um percurso que não indica o país.
- **Como evitar:** não busque lugares, e não crie nem importe percursos.
- **Link:** [Mapas e privacidade](https://www.apple.com/legal/privacy/data/pt-br/apple-maps/)

### Open-Meteo (serviço de altitude padrão)

- **Quais dados:** as coordenadas de pontos do seu percurso.
- **Por quê:** para obter a altitude do percurso.
- **Quando:** quando você cria um percurso, a menos que escolha IGN / Géoplateforme.
- **Como evitar:** escolha IGN / Géoplateforme, ou não crie percursos no app.
- **Link:** [Privacidade do Open-Meteo](https://open-meteo.com/en/terms)

### IGN / Géoplateforme (serviço de altitude opcional)

- **Quais dados:** as coordenadas de pontos do seu percurso.
- **Por quê:** para obter a altitude do percurso.
- **Quando:** quando você cria um percurso, somente se escolher este serviço.
- **Como evitar:** mantenha o Open-Meteo, ou não crie percursos no app.
- **Link:** [Privacidade do IGN](https://www.ign.fr/institut/donnees-caractere-personnel)

### Apple Look Around ou Google Street View (opcional, desativado por padrão)

- **Quais dados:** sua posição simulada no percurso, e não sua localização real.
- **Por quê:** para mostrar imagens de rua ao longo do percurso.
- **Quando:** durante um percurso GPX em ambiente interno, somente se você ativar as imagens de rua. A posição é enviada à Apple ou ao Google, conforme sua escolha.
- **Como evitar:** deixe as imagens de rua desativadas.
- **Links:** [Mapas e privacidade](https://www.apple.com/legal/privacy/data/pt-br/apple-maps/), [Privacidade do Google](https://policies.google.com/privacy?hl=pt-BR)

### Firebase Crashlytics (Google)

- **Quais dados:** relatórios de falhas do app, e erros dos serviços de altitude e de imagens de rua. Se uma imagem de rua não carregar, o relatório contém as coordenadas do ponto simulado no percurso.
- **Por quê:** para encontrar e corrigir os problemas do app.
- **Quando:** quando o app falha ou quando um desses serviços apresenta erro.
- **Como evitar:** o app não tem um ajuste para desativar esses relatórios. Se as imagens de rua continuarem desativadas, nenhuma coordenada de imagem de rua é enviada.
- **Link:** [Privacidade do Firebase](https://firebase.google.com/support/privacy)

## Recursos

Este app usa recursos de interface do sistema Apple (SF Symbols) e arquivos `.zwo` fornecidos pelo usuário.  
Assets de marcas de terceiros (ex.: botão do Strava) são usados conforme diretrizes de marca.
