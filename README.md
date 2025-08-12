# Mapa da Paraíba com Campus do IFPB

Este projeto gera uma imagem da Paraíba com seus municípios e a localização de alguns campi do IFPB, usando um serviço WMS hospedado localmente no GeoServer.

> O serviço WMS utilizado está configurado para rodar apenas localmente, portanto o código não funciona fora do meu ambiente.

## Descrição
O script em Python:
- Consulta um serviço WMS do GeoServer.
- Renderiza as camadas de municípios e de pontos de campus cadastrados.
- Salva a imagem resultante em PNG.

## Como o código foi feito

1. **Criação da tabela no PostGIS**  
   - Foi criada uma tabela no banco de dados PostGIS para armazenar as coordenadas dos campi do IFPB.  
   - Atualmente, a tabela contém apenas alguns campi, e não a lista completa de unidades.

2. **Configuração no GeoServer**  
   - A tabela do PostGIS foi publicada no GeoServer como camada vetorial (`atv_bd2:campus_ifpb`).  
   - Também foi adicionada a camada vetorial dos municípios (`minicipiosdapb:PARAIBA_MUNICIPIOS`).

3. **Definição do endereço do serviço WMS**  
   - URL base do GeoServer local: `http://localhost:9090/geoserver/atv_bd2/wms`.

4. **Parâmetros do WMS**  
   - `service=WMS` → serviço de mapas.  
   - `version=1.1.0` → versão do protocolo.  
   - `request=GetMap` → operação para gerar mapa.  
   - `layers` → camadas a serem exibidas (municípios e campi).  
   - `bbox` → coordenadas da área de interesse (Paraíba).  
   - `width`/`height` → dimensões da imagem.  
   - `srs=EPSG:4326` → sistema de coordenadas.  
   - `format=image/png` → formato da imagem.  
   - `transparent=true` → fundo transparente.

5. **Requisição HTTP em Python**  
   - Usada a biblioteca `requests` para fazer a requisição GET ao WMS.  
   - Os bytes retornados foram tratados com a biblioteca `Pillow (PIL)` para exibir e salvar a imagem.

## Resultado
Mapa gerado pelo script (municípios + alguns campi do IFPB):

![Mapa da Paraíba com Campus do IFPB](paraiba_com_campus_IFPB.png)

---

🖤 **Obrigada por visitar este repositório!**
