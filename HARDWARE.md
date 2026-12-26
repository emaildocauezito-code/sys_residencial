# Candidato para o primeiro aparelho

Escolha registrada a pedido do usuário: Lenovo Tab M9 novo, 4 GB de RAM, 64 GB, Wi-Fi, tela de 9 polegadas. Candidato para validação, ainda não comprado nem testado fisicamente.

Oferta encontrada: R$ 599 na loja Vivo. Preço, estoque, entrega para o CEP e acessórios precisam ser reconfirmados antes da compra.

https://store.vivo.com.br/tablet-lenovo-tab-m9-wi-fi-4gb-ram-64gb-tela-9-octa-core-android-cam-traseira-8mp-frontal-2mp-prata/p/22022057

## Plano de implementação

1. Manter o Android e reaproveitar HTML, CSS e JavaScript do projeto.
2. Preparar endereço HTTPS de teste acessível pelo tablet. O endereço 127.0.0.1 do computador não funciona como endereço do computador no tablet.
3. Testar a interface no navegador antes de restringir o aparelho.
4. Avaliar Fully Kiosk Browser como navegador dedicado. Para restrições mais fortes, provisionar como Device Owner seguindo a documentação oficial; normalmente exige aparelho novo ou restauração de fábrica. Definir saída de manutenção protegida e guardar a configuração.
5. Validar inicialização após reinício, bloqueio de navegação e notificações, recuperação de Wi-Fi, áudio, microfone, repouso e uso prolongado na tomada. Partida após bateria totalmente descarregada é um teste separado.
6. Implementar e validar funcionamento offline e alarmes confiáveis; o simulador atual não comprova execução em segundo plano. Chamadas e sincronização ainda são demonstrativas.

O suporte empresarial documentado é um indicativo de compatibilidade, não um teste do aparelho com a configuração final. Eventual licença do quiosque e suporte de parede não estão incluídos na oferta do tablet.

Referências:

- https://www.fully-kiosk.com/docs/en/management/device-provisioning
- https://www.fully-kiosk.com/docs/en/features/kiosk-mode
- https://developer.android.com/work/dpc/dedicated-devices/lock-task-mode
