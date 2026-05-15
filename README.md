# 📶 Conectar ao WIFI-UFV2 via Linha de Comando (Linux)

Tutorial para conectar à rede **WIFI-UFV2** da UFV usando `nmcli` no terminal.

---

## Pré-requisitos

- Linux com NetworkManager instalado
- Credenciais do portal/sistema acadêmico da UFV

---

## Passo 1 — Criar a conexão

Execute o comando abaixo, substituindo `SEU_USUARIO` e `SUA_SENHA` pelas suas credenciais da UFV:

```bash
nmcli connection add type wifi ssid "WIFI-UFV2" \
  wifi-sec.key-mgmt wpa-eap \
  802-1x.eap peap \
  802-1x.phase2-auth mschapv2 \
  802-1x.identity "SEU_USUARIO" \
  802-1x.password "SUA_SENHA" \
  802-1x.system-ca-certs no
```

> ⚠️ Use as mesmas credenciais do portal acadêmico / SIG@UFV.

---

## Passo 2 — Ativar a conexão

```bash
nmcli connection up "WIFI-UFV2"
```

---

## Observações

- O perfil fica salvo pelo NetworkManager — nas próximas vezes a conexão sobe automaticamente.
- Caso precise remover o perfil: `nmcli connection delete "WIFI-UFV2"`
- Testado em distribuições com NetworkManager (Ubuntu, Fedora, Arch, etc.)
