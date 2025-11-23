# Heimdall Scan 👁️🛡️

Heimdall Scan é um protótipo de **file scanner em C++20**, orientado a boas práticas de arquitetura (camadas, separação de responsabilidades e inversão de dependência).  
A proposta é servir como **laboratório de segurança + arquitetura**: simples o bastante para estudar, mas já com estrutura pensada para crescer.

> ⚠️ **Aviso**  
> Este projeto é **educacional**.  
> Não é um antivírus e **não deve** ser utilizado como solução de segurança em produção.

---

## ✨ Visão geral

Na versão atual (**v1**), o Heimdall Scan:

- Escaneia **um arquivo** ou um **diretório recursivamente** (via CLI).
- Calcula um **hash simples** (soma de bytes em hexadecimal) para cada arquivo.
- Carrega um conjunto de **assinaturas de hash** a partir de um arquivo texto.
- Compara o hash calculado com as assinaturas e classifica o arquivo como:

  - `LIMPO`
  - `MALICIOSO (assinatura: <ID>)`

A ideia é evoluir esse núcleo para:

- suportar algoritmos de hash reais (SHA-256, por exemplo),
- tipos de assinatura diferentes (padrão de bytes, heurísticas),
- modos de uso mais amigáveis (CLI interativo, saída em JSON, etc.).

---

## 🧱 Arquitetura e design

O projeto é organizado em camadas, aproximando-se de uma **Clean Architecture simplificada**:

```text
HeimdallScan/
  CMakeLists.txt
  signatures/
    signatures.txt
  src/
    main.cpp

    app/               # Orquestração do caso de uso
      ScanController.h
      ScanController.cpp

    core/              # Regra de negócio / domínio
      ThreatLevel.h
      ScanResult.h
      Signature.h
      FileScanner.h
      FileScanner.cpp
      SignatureMatcher.h
      SignatureMatcher.cpp

    infrastructure/    # Acesso a recursos externos
      SignatureRepository.h
      TextFileSignatureRepository.h
      TextFileSignatureRepository.cpp
