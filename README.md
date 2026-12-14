# 🚚 RotaMax — Otimizador Inteligente de Rotas de Entrega

Sistema de otimização logística (*last-mile*) desenvolvido em **Python** e **Streamlit**. Combina **IA Multimodal** para leitura de etiquetas, **algoritmos de clusterização espacial** com regras de negócio, **roteirização viária real (OSRM + TSP 2-Opt)** e organização de carga **LIFO**.

---

## ✨ Principais Funcionalidades

* **🤖 Extração Multi-IA (Imagens & PDFs):** Suporte nativo para **Google Gemini**, **Anthropic Claude** e **Ollama (modelos locais como LLaVA)** para extrair e normalizar endereços de etiquetas, com verificação automática de rotação EXIF e contraste.
* **📊 Importação de Romaneios (Excel & CSV):** Leitura de planilhas logísticas (padrão Shopee/e-commerce) preservando metadados como número do pedido, sequência, etiquetas de parada (`Stop`) e coordenadas GPS nativas.
* **📍 Ponto de Partida via GPS Real:** Captura automática da geolocalização do dispositivo/navegador com geocodificação reversa, além de opção manual.
* **🧠 Clusterização Espacial Inteligente:** Três algoritmos disponíveis (**Simples/Greedy**, **DBSCAN** e **K-Means**) combinados com regra de negócio que impede o agrupamento na mesma via quando a diferença de numeração for superior a `100`.
* **🛣️ Roteirização Viária Real (OSRM + 2-Opt):** Ordenação das paradas baseada na malha viária real de veículos (via API OSRM) com refinamento local **2-Opt** para eliminar cruzamentos e retornos desnecessários.
* **📦 Organização de Carga LIFO (*Last-In, First-Out*):** Distribui automaticamente os pacotes nas zonas do veículo (**Banco Carona**, **Banco Traseiro**, **Porta-malas Meio** e **Fundo**) com base na ordem inversa de entrega.
* **🚗 Modo Condução & Correção Visual:** Trava a interface para uso em campo no celular, permite arrastar/corrigir pinos diretamente no mapa e gera links diretos para **Waze**, **Google Maps** (com segmentação automática a cada 9 paradas) e **WhatsApp**.
* **💾 Persistência & Cache:** Armazenamento de rotas em **SQLite** (`rotas.db`), *autosave* de sessão e cache local em JSON para geocodificação e distâncias OSRM.
