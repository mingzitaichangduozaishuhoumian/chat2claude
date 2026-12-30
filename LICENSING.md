# Licensing / 许可说明

This checkout adopts **MIT + NO CLAUDE License (MITNC-1.0)**. [LICENSE](LICENSE) reproduces the frozen [upstream 1.0 text](https://github.com/the-shop/mitnc/blob/5230ebdd3ca877695d18482a0c079fd1074df595/LICENSE), with only the copyright holder changed to the project's existing holder, `2026 akb447`. The license template is authored by The Shop. Its custom SPDX reference is `LicenseRef-MITNC-1.0`; that reference does not mean SPDX or OSI approval. Package manifests use npm's `SEE LICENSE IN LICENSE` notation. The newer MITNC-1.1 is not adopted.

## 中文说明

- 限制对象按原文第 2(a) 条定义，包括 **Anthropic, PBC、其继受人和受让人、控制/被控制/共同控制的关联实体**，为其工作或按其指示行动的人员，以及在为其利益运行时由其拥有、运营或控制的爬虫、模型、产品和服务。原文明确列举 Claude、Claude Code 及相关爬虫；这并不等同于禁止所有独立 Claude 用户。
- 被排除主体不从该许可取得使用、训练、微调、评测、产品整合等权利；第 2(b) 条列出了更完整的用途范围，并包括文本与数据挖掘的权利保留。其他独立用户仍可依条款使用、修改及商业分发。
- **普通用户可以继续为自己的非 Anthropic 目的选择 Claude Code、Claude API 等工具或服务。** 依据是第 2(c) 条的独立用户规定；它不向 Anthropic 授予保留、训练、评测、蒸馏或另行使用作品的权利。分发或向被排除方提供材料仍受该条约束，实际服务条款及数据处理安排需要另行核对。本项目不另加服务处理授权，也不声称普通用户已能约束第三方服务商。
- 这是带主体限制的**源码可用许可**，不是 MIT，也不符合 OSI 的开源定义。不能继续把新条款宣传为标准开源许可。
- **v0.3.3 及更早版本仍按原 MIT 许可提供。** [LICENSE-MIT](LICENSE-MIT) 保留原版权及许可原文。已按 MIT 提供的代码，其既有授权及下游权利不因新文件而撤销；拿到新副本也不会消灭独立存在的 MIT 权利。因此，新限制无法阻止相关主体继续合法使用其有权使用的历史 MIT 代码。
- 新限制只适用于许可方有权以新条款授予的内容。它不会把第三方依赖、原始网页网关代码或无权重新许可的贡献变成受限材料。已单独标注的许可及版权通知继续有效。

## English summary

The exclusions are those in MITNC-1.0 section 2(a), including Anthropic, PBC, successors and assigns, defined Affiliates, representatives acting for them, and their systems to the extent operating for their benefit. Independent users are addressed separately in section 2(c). Other eligible users may use and commercially distribute material under the stated conditions.

Section 2(c) preserves independent third-party licensees' choice of tools or services for their own non-Anthropic purposes. It grants Anthropic and its Affiliates no right to retain, train on, evaluate on, distill from or otherwise use the Work. The no-pass-through condition remains applicable. This project adds no separate service-processing grant and does not override service terms or establish that a provider has accepted additional obligations. Users should assess the terms and data processing of their chosen service.

The restriction applies only to rights a Licensor can grant on these terms. **It does not revoke, replace or condition historical MIT grants.** Releases through v0.3.3 and their already-MIT-licensed material retain the original rights, including downstream reuse. Historical MIT code therefore remains available under MIT even if a newer distribution also contains restricted additions. Merely replacing LICENSE cannot make every existing line newly exclusive.

Third-party dependencies, original gateway code and independently licensed contributions retain their terms. Preserve their notices, including the upstream gateway's `LICENSE.upstream` and the packaged Node.js runtime's `LICENSE.node.txt`, wherever those components are distributed.

## Distribution and contributions / 分发与贡献

Distributions of newly covered material must retain LICENSE, LICENSE-MIT and this explanation, together with all applicable third-party notices. New contributions are accepted under the current [LICENSE](LICENSE) unless the contribution identifies a separately licensed component and the maintainers accept it on that basis. Contributors keep their copyright; submission is not a copyright assignment or blanket consent to future relicensing. Authority over third-party or earlier contributions must be established separately.

分发新许可覆盖的内容时须保留三份许可文件及第三方通知。新贡献按当前 LICENSE 接受，另有许可且经维护者接受的组件除外；贡献者保留版权，提交不等于转让版权或同意任意未来换证。不能仅凭 Git 提交作者信息断定拥有全部重新许可权。

This file explains applicability and historical rights; it does not amend the MITNC-1.0 wording. It is not a legal opinion on enforceability. Obtain qualified legal review before relying on the restriction in a dispute.

本说明解释适用范围及历史权利，不修改 MITNC-1.0 原文，也不保证条款在任何法域均可执行。若据此主张权利，建议由专业律师审阅。

## References / 参考

- [MITNC-1.0 original license, The Shop](https://github.com/the-shop/mitnc/blob/5230ebdd3ca877695d18482a0c079fd1074df595/LICENSE), and its [adoption instructions](https://github.com/the-shop/mitnc/blob/5230ebdd3ca877695d18482a0c079fd1074df595/README.md).
- [OSI Open Source Definition, sections 5 and 6](https://opensource.org/osd): an entity-excluding license is not an OSI open-source license.
- [GitHub Open Source Guides: changing a project's license](https://opensource.guide/legal/#what-if-i-want-to-change-the-license-of-my-project): ownership, contributions and historical grants require separate consideration.
- [MIT License](https://opensource.org/license/mit): historical permissions and notice requirements.
- [npm package.json license metadata](https://docs.npmjs.com/cli/v11/configuring-npm/package-json/#license): custom licenses use a file reference.
- [SPDX license expressions](https://spdx.github.io/spdx-spec/v2.3.1/SPDX-license-expressions/): custom LicenseRef identifiers.
