# DỰ ÁN THH-EVM-001 — BƯỚC 1: LEGAL ENTITY REGISTRY & 20 HỒ SƠ EVM KHỞI TẠO

**Ngày khởi tạo:** 04/12/2026  
**Phiên bản hệ thống:** Legal-Based EVM v2.0  
**Trạng thái:** Phase 1 Execution (Gate 00 Screening & JSON Initialization)

---

## PHẦN 1: DELIVERABLE #1 — LEGAL ENTITY REGISTRY (KẾT QUẢ GATE 00)

Bảng dưới đây ghi nhận kết quả phân loại sơ bộ qua **Gate 00 (Legal Capacity Gate)** đối với 5 thực thể trong phạm vi thẩm định. *Lưu ý: Các thông tin về mã số đăng ký và điều lệ nội bộ cần được đối chiếu với hồ sơ pháp lý gốc (E5/E6) trong Tuần 1.*

| Mã định danh EVM | Tên thực thể / Viết tắt | Quốc gia / Tài phán | Phân loại Gate 00 | Căn cứ pháp lý áp dụng | Năng lực sở hữu & Phát hành vốn ($G_0$) | Ghi chú thẩm định trọng tâm |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **ENT-01** | **IonQ, Inc.** (`IonQ`) | Hoa Kỳ (Delaware) | `COMMERCIAL_ENTITY` (Public Corporation) | DGCL (§152, §219); Securities Exchange Act 1934 | **Phát hành:** Có (Cổ phần phổ thông, ưu đãi, chứng khoán chuyển đổi).<br>**Nắm giữ:** Có (Đầu tư trực tiếp hoặc qua SPV/công ty con). | Niêm yết công khai (NYSE: IONQ). Kiểm tra SEC Form 10-K, 8-K, Schedule 13D/13G và danh sách công ty con (Exhibit 21.1). |
| **ENT-02** | **International Centre for Interdisciplinary Science and Education** (`ICISE`) | Việt Nam (Quy Nhơn, Bình Định / Gia Lai) | `NON_COMMERCIAL_ENTITY` / `SCIENCE_ORG` *(Cần xác minh pháp nhân vận hành)* | BLDS 2015 (Đ.75, 76); Luật KH&CN 93/2025/QH15 (Đ.42-43); NĐ 262/2025/NĐ-CP | **Phát hành:** Không có cấu trúc cổ phần (nếu là tổ chức phi thương mại).<br>**Nắm giữ:** Cần kiểm tra điều lệ và quy chế tài sản về quyền góp vốn thành lập doanh nghiệp spin-off. | Không mặc định là công ty cổ phần. Cần tách bạch pháp nhân vận hành ICISE với Hội Gặp gỡ Việt Nam (Rencontres du Vietnam). |
| **ENT-03** | **Institute For Interdisciplinary Research in Science and Education** (`IFIRSE`) | Việt Nam | `SCIENCE_ORG` *(Cần xác minh tư cách pháp nhân độc lập hay trực thuộc)* | Luật KH&CN 93/2025/QH15 (Đ.42, 43, 45); NĐ 262/2025/NĐ-CP | **Phát hành:** Không (nếu là viện nghiên cứu phi lợi nhuận/trực thuộc).<br>**Nắm giữ:** Có thể góp vốn vào doanh nghiệp thương mại hóa IP (Đ.45 Luật KH&CN 2025) nếu có tư cách pháp nhân độc lập. | Phải xác minh IFIRSE có con dấu, tài khoản riêng và Giấy chứng nhận đăng ký hoạt động KH&CN độc lập hay là đơn vị trực thuộc ICISE. |
| **ENT-04** | **Vietnam School of Artificial Intelligence and Quantum Computing** (`VSAIQC`) | Việt Nam | `TO_BE_VERIFIED` *(Nghi vấn `NON_LEGAL_ENTITY` / Chương trình đào tạo)* | BLDS 2015 (Đ.74); Luật KH&CN 93/2025/QH15 | **Phát hành:** Không (nếu chỉ là chuỗi trường hè/chương trình học thuật).<br>**Nắm giữ:** Không có năng lực chủ thể độc lập nếu không có tư cách pháp nhân. | Rủi ro gắn mã `L01` cao nếu coi VSAIQC là chủ thể nhận cổ phần. Cần truy tìm pháp nhân đứng ra tổ chức và quản lý tài chính cho VSAIQC. |
| **ENT-05** | **University of Transport Ho Chi Minh City** (`UTH`) | Việt Nam (TP. Hồ Chí Minh) | `PUBLIC_INSTITUTION` (Cơ sở giáo dục đại học công lập) | Luật Giáo dục Đại học; Luật KH&CN 93/2025/QH15 (Đ.45); Luật Quản lý, sử dụng tài sản công | **Phát hành:** Không.<br>**Nắm giữ:** Được phép thành lập, tham gia thành lập hoặc góp vốn vào doanh nghiệp KH&CN để thương mại hóa kết quả nghiên cứu (Đ.45 Luật KH&CN 2025) theo cơ chế tự chủ. | Kiểm tra chặt chẽ thẩm quyền phê duyệt, nguồn vốn góp (tài sản công hay quỹ phát triển hoạt động sự nghiệp) và các doanh nghiệp trực thuộc/liên kết. |

---

## PHẦN 2: DELIVERABLE #3 — KHỞI TẠO 20 BỘ HỒ SƠ EVM JSON (20 DIRECTED PAIRS)

Dưới đây là 20 bản ghi JSON độc lập tương ứng với 20 hướng truy vấn ($A \rightarrow B$). Hệ thống đã tự động gán `jurisdiction`, `applicable_laws` và `verification_type` theo đúng Ma trận pháp lý v2.0.

```json
[
  {
    "project": "THH-EVM-001",
    "version": "2.0.0",
    "record_id": "EVM-01-02",
    "verification_type": "DIRECT_OR_INDIRECT_EQUITY",
    "relationship": {
      "source_entity": "ENT-01 (IonQ, Inc.)",
      "target_entity": "ENT-02 (ICISE)"
    },
    "legal_framework": {
      "jurisdiction": ["US-DE", "VN"],
      "entity_type": "COMMERCIAL_TO_NON_COMMERCIAL_OR_SCIENCE_ORG",
      "applicable_laws": [
        "DGCL §152",
        "VN Investment Law 143/2025/QH15 (Art. 18-21)",
        "VN Science, Technology & Innovation Law 93/2025/QH15",
        "VN Civil Code 91/2015/QH13 (Art. 75-76)"
      ],
      "legal_capacity": "PENDING_TARGET_CAPACITY_CHECK",
      "foreign_investment_review": "REQUIRED_IF_EQUITY_FOUND",
      "legal_compliance": "PENDING"
    },
    "equity": { "instrument": null, "ownership_percentage": null, "voting_percentage": null, "economic_interest": null },
    "transaction": { "type": null, "agreement_status": "UNKNOWN", "payment_status": "UNKNOWN", "issuance_status": "UNKNOWN" },
    "ownership": { "direct": false, "indirect": false, "chain": [], "ubo": "UNVERIFIED" },
    "evidence": { "level": "E0", "documents": [], "independent_verification": false },
    "current_status": { "state": "V0", "effective_date": null, "last_verified": "2026-12-04" },
    "anomalies": [],
    "conclusion": "INCONCLUSIVE"
  },
  {
    "project": "THH-EVM-001",
    "version": "2.0.0",
    "record_id": "EVM-02-01",
    "verification_type": "DIRECT_OR_INDIRECT_EQUITY",
    "relationship": {
      "source_entity": "ENT-02 (ICISE)",
      "target_entity": "ENT-01 (IonQ, Inc.)"
    },
    "legal_framework": {
      "jurisdiction": ["VN", "US-DE"],
      "entity_type": "SCIENCE_ORG_TO_COMMERCIAL",
      "applicable_laws": [
        "VN Investment Law 143/2025/QH15 (Offshore Investment)",
        "VN Science, Technology & Innovation Law 93/2025/QH15",
        "DGCL §219",
        "SEC Reg 13D-G"
      ],
      "legal_capacity": "PENDING_SOURCE_CAPACITY_CHECK",
      "foreign_investment_review": "REQUIRED_OFFSHORE_CAPITAL_CHECK",
      "legal_compliance": "PENDING"
    },
    "equity": { "instrument": null, "ownership_percentage": null, "voting_percentage": null, "economic_interest": null },
    "transaction": { "type": null, "agreement_status": "UNKNOWN", "payment_status": "UNKNOWN", "issuance_status": "UNKNOWN" },
    "ownership": { "direct": false, "indirect": false, "chain": [], "ubo": "UNVERIFIED" },
    "evidence": { "level": "E0", "documents": [], "independent_verification": false },
    "current_status": { "state": "V0", "effective_date": null, "last_verified": "2026-12-04" },
    "anomalies": [],
    "conclusion": "INCONCLUSIVE"
  },
  {
    "project": "THH-EVM-001",
    "version": "2.0.0",
    "record_id": "EVM-01-03",
    "verification_type": "DIRECT_OR_INDIRECT_EQUITY",
    "relationship": {
      "source_entity": "ENT-01 (IonQ, Inc.)",
      "target_entity": "ENT-03 (IFIRSE)"
    },
    "legal_framework": {
      "jurisdiction": ["US-DE", "VN"],
      "entity_type": "COMMERCIAL_TO_SCIENCE_ORG",
      "applicable_laws": [
        "VN Investment Law 143/2025/QH15",
        "VN Science, Technology & Innovation Law 93/2025/QH15 (Art. 42-45)",
        "Decree 262/2025/ND-CP"
      ],
      "legal_capacity": "PENDING_INDEPENDENT_LEGAL_PERSONALITY_CHECK",
      "foreign_investment_review": "REQUIRED_IF_EQUITY_FOUND",
      "legal_compliance": "PENDING"
    },
    "equity": { "instrument": null, "ownership_percentage": null, "voting_percentage": null, "economic_interest": null },
    "transaction": { "type": null, "agreement_status": "UNKNOWN", "payment_status": "UNKNOWN", "issuance_status": "UNKNOWN" },
    "ownership": { "direct": false, "indirect": false, "chain": [], "ubo": "UNVERIFIED" },
    "evidence": { "level": "E0", "documents": [], "independent_verification": false },
    "current_status": { "state": "V0", "effective_date": null, "last_verified": "2026-12-04" },
    "anomalies": [],
    "conclusion": "INCONCLUSIVE"
  },
  {
    "project": "THH-EVM-001",
    "version": "2.0.0",
    "record_id": "EVM-03-01",
    "verification_type": "DIRECT_OR_INDIRECT_EQUITY",
    "relationship": {
      "source_entity": "ENT-03 (IFIRSE)",
      "target_entity": "ENT-01 (IonQ, Inc.)"
    },
    "legal_framework": {
      "jurisdiction": ["VN", "US-DE"],
      "entity_type": "SCIENCE_ORG_TO_COMMERCIAL",
      "applicable_laws": [
        "VN Science, Technology & Innovation Law 93/2025/QH15 (Art. 45)",
        "VN Investment Law 143/2025/QH15",
        "DGCL §219",
        "SEC Reg 13D-G"
      ],
      "legal_capacity": "PENDING_SOURCE_CAPACITY_CHECK",
      "foreign_investment_review": "REQUIRED_OFFSHORE_CAPITAL_CHECK",
      "legal_compliance": "PENDING"
    },
    "equity": { "instrument": null, "ownership_percentage": null, "voting_percentage": null, "economic_interest": null },
    "transaction": { "type": null, "agreement_status": "UNKNOWN", "payment_status": "UNKNOWN", "issuance_status": "UNKNOWN" },
    "ownership": { "direct": false, "indirect": false, "chain": [], "ubo": "UNVERIFIED" },
    "evidence": { "level": "E0", "documents": [], "independent_verification": false },
    "current_status": { "state": "V0", "effective_date": null, "last_verified": "2026-12-04" },
    "anomalies": [],
    "conclusion": "INCONCLUSIVE"
  },
  {
    "project": "THH-EVM-001",
    "version": "2.0.0",
    "record_id": "EVM-01-04",
    "verification_type": "DIRECT_OR_INDIRECT_EQUITY",
    "relationship": {
      "source_entity": "ENT-01 (IonQ, Inc.)",
      "target_entity": "ENT-04 (VSAIQC)"
    },
    "legal_framework": {
      "jurisdiction": ["US-DE", "VN"],
      "entity_type": "COMMERCIAL_TO_UNVERIFIED_ENTITY",
      "applicable_laws": [
        "VN Civil Code 91/2015/QH13 (Art. 74)",
        "VN Enterprise Law 59/2020/QH14 (amended 76/2025/QH15)"
      ],
      "legal_capacity": "HIGH_RISK_NON_LEGAL_ENTITY",
      "foreign_investment_review": "NOT_ASSESSED",
      "legal_compliance": "PENDING"
    },
    "equity": { "instrument": null, "ownership_percentage": null, "voting_percentage": null, "economic_interest": null },
    "transaction": { "type": null, "agreement_status": "UNKNOWN", "payment_status": "UNKNOWN", "issuance_status": "UNKNOWN" },
    "ownership": { "direct": false, "indirect": false, "chain": [], "ubo": "UNVERIFIED" },
    "evidence": { "level": "E0", "documents": [], "independent_verification": false },
    "current_status": { "state": "V0", "effective_date": null, "last_verified": "2026-12-04" },
    "anomalies": [],
    "conclusion": "INCONCLUSIVE"
  },
  {
    "project": "THH-EVM-001",
    "version": "2.0.0",
    "record_id": "EVM-04-01",
    "verification_type": "DIRECT_OR_INDIRECT_EQUITY",
    "relationship": {
      "source_entity": "ENT-04 (VSAIQC)",
      "target_entity": "ENT-01 (IonQ, Inc.)"
    },
    "legal_framework": {
      "jurisdiction": ["VN", "US-DE"],
      "entity_type": "UNVERIFIED_ENTITY_TO_COMMERCIAL",
      "applicable_laws": [
        "VN Civil Code 91/2015/QH13 (Art. 74)",
        "DGCL §219"
      ],
      "legal_capacity": "HIGH_RISK_NON_LEGAL_ENTITY",
      "foreign_investment_review": "NOT_ASSESSED",
      "legal_compliance": "PENDING"
    },
    "equity": { "instrument": null, "ownership_percentage": null, "voting_percentage": null, "economic_interest": null },
    "transaction": { "type": null, "agreement_status": "UNKNOWN", "payment_status": "UNKNOWN", "issuance_status": "UNKNOWN" },
    "ownership": { "direct": false, "indirect": false, "chain": [], "ubo": "UNVERIFIED" },
    "evidence": { "level": "E0", "documents": [], "independent_verification": false },
    "current_status": { "state": "V0", "effective_date": null, "last_verified": "2026-12-04" },
    "anomalies": [],
    "conclusion": "INCONCLUSIVE"
  },
  {
    "project": "THH-EVM-001",
    "version": "2.0.0",
    "record_id": "EVM-01-05",
    "verification_type": "DIRECT_OR_INDIRECT_EQUITY",
    "relationship": {
      "source_entity": "ENT-01 (IonQ, Inc.)",
      "target_entity": "ENT-05 (UTH)"
    },
    "legal_framework": {
      "jurisdiction": ["US-DE", "VN"],
      "entity_type": "COMMERCIAL_TO_PUBLIC_UNIVERSITY",
      "applicable_laws": [
        "VN Higher Education Law",
        "VN Investment Law 143/2025/QH15",
        "VN Science, Technology & Innovation Law 93/2025/QH15 (Art. 45)"
      ],
      "legal_capacity": "NO_DIRECT_EQUITY_IN_PUBLIC_UNI_CHECK_SPINOFF",
      "foreign_investment_review": "REQUIRED_IF_JOINT_VENTURE_OR_SPINOFF",
      "legal_compliance": "PENDING"
    },
    "equity": { "instrument": null, "ownership_percentage": null, "voting_percentage": null, "economic_interest": null },
    "transaction": { "type": null, "agreement_status": "UNKNOWN", "payment_status": "UNKNOWN", "issuance_status": "UNKNOWN" },
    "ownership": { "direct": false, "indirect": false, "chain": [], "ubo": "UNVERIFIED" },
    "evidence": { "level": "E0", "documents": [], "independent_verification": false },
    "current_status": { "state": "V0", "effective_date": null, "last_verified": "2026-12-04" },
    "anomalies": [],
    "conclusion": "INCONCLUSIVE"
  },
  {
    "project": "THH-EVM-001",
    "version": "2.0.0",
    "record_id": "EVM-05-01",
    "verification_type": "DIRECT_OR_INDIRECT_EQUITY",
    "relationship": {
      "source_entity": "ENT-05 (UTH)",
      "target_entity": "ENT-01 (IonQ, Inc.)"
    },
    "legal_framework": {
      "jurisdiction": ["VN", "US-DE"],
      "entity_type": "PUBLIC_UNIVERSITY_TO_COMMERCIAL",
      "applicable_laws": [
        "VN Science, Technology & Innovation Law 93/2025/QH15 (Art. 45)",
        "VN Law on Management and Use of Public Assets",
        "VN Investment Law 143/2025/QH15"
      ],
      "legal_capacity": "RESTRICTED_PUBLIC_ASSET_REGULATIONS",
      "foreign_investment_review": "REQUIRED_OFFSHORE_CAPITAL_CHECK",
      "legal_compliance": "PENDING"
    },
    "equity": { "instrument": null, "ownership_percentage": null, "voting_percentage": null, "economic_interest": null },
    "transaction": { "type": null, "agreement_status": "UNKNOWN", "payment_status": "UNKNOWN", "issuance_status": "UNKNOWN" },
    "ownership": { "direct": false, "indirect": false, "chain": [], "ubo": "UNVERIFIED" },
    "evidence": { "level": "E0", "documents": [], "independent_verification": false },
    "current_status": { "state": "V0", "effective_date": null, "last_verified": "2026-12-04" },
    "anomalies": [],
    "conclusion": "INCONCLUSIVE"
  },
  {
    "project": "THH-EVM-001",
    "version": "2.0.0",
    "record_id": "EVM-02-03",
    "verification_type": "GOVERNANCE_AND_ENTITY_STRUCTURE",
    "relationship": {
      "source_entity": "ENT-02 (ICISE)",
      "target_entity": "ENT-03 (IFIRSE)"
    },
    "legal_framework": {
      "jurisdiction": ["VN"],
      "entity_type": "SCIENCE_ORG_TO_SCIENCE_ORG",
      "applicable_laws": [
        "VN Science, Technology & Innovation Law 93/2025/QH15 (Art. 42-43)",
        "Decree 262/2025/ND-CP",
        "VN Civil Code 91/2015/QH13 (Art. 75-76)"
      ],
      "legal_capacity": "VERIFY_FOUNDING_AND_SUBSIDIARY_CHARTER",
      "foreign_investment_review": "NOT_APPLICABLE",
      "legal_compliance": "PENDING"
    },
    "equity": { "instrument": null, "ownership_percentage": null, "voting_percentage": null, "economic_interest": null },
    "transaction": { "type": null, "agreement_status": "UNKNOWN", "payment_status": "UNKNOWN", "issuance_status": "UNKNOWN" },
    "ownership": { "direct": false, "indirect": false, "chain": [], "ubo": "UNVERIFIED" },
    "evidence": { "level": "E0", "documents": [], "independent_verification": false },
    "current_status": { "state": "V0", "effective_date": null, "last_verified": "2026-12-04" },
    "anomalies": [],
    "conclusion": "INCONCLUSIVE"
  },
  {
    "project": "THH-EVM-001",
    "version": "2.0.0",
    "record_id": "EVM-03-02",
    "verification_type": "GOVERNANCE_AND_ENTITY_STRUCTURE",
    "relationship": {
      "source_entity": "ENT-03 (IFIRSE)",
      "target_entity": "ENT-02 (ICISE)"
    },
    "legal_framework": {
      "jurisdiction": ["VN"],
      "entity_type": "SCIENCE_ORG_TO_SCIENCE_ORG",
      "applicable_laws": [
        "VN Science, Technology & Innovation Law 93/2025/QH15 (Art. 42-43)",
        "VN Civil Code 91/2015/QH13 (Art. 75-76)"
      ],
      "legal_capacity": "VERIFY_FOUNDING_AND_SUBSIDIARY_CHARTER",
      "foreign_investment_review": "NOT_APPLICABLE",
      "legal_compliance": "PENDING"
    },
    "equity": { "instrument": null, "ownership_percentage": null, "voting_percentage": null, "economic_interest": null },
    "transaction": { "type": null, "agreement_status": "UNKNOWN", "payment_status": "UNKNOWN", "issuance_status": "UNKNOWN" },
    "ownership": { "direct": false, "indirect": false, "chain": [], "ubo": "UNVERIFIED" },
    "evidence": { "level": "E0", "documents": [], "independent_verification": false },
    "current_status": { "state": "V0", "effective_date": null, "last_verified": "2026-12-04" },
    "anomalies": [],
    "conclusion": "INCONCLUSIVE"
  },
  {
    "project": "THH-EVM-001",
    "version": "2.0.0",
    "record_id": "EVM-02-04",
    "verification_type": "PROGRAM_HOSTING_OR_EQUITY",
    "relationship": {
      "source_entity": "ENT-02 (ICISE)",
      "target_entity": "ENT-04 (VSAIQC)"
    },
    "legal_framework": {
      "jurisdiction": ["VN"],
      "entity_type": "SCIENCE_ORG_TO_UNVERIFIED_ENTITY",
      "applicable_laws": [
        "VN Civil Code 91/2015/QH13 (Art. 74)",
        "VN Science, Technology & Innovation Law 93/2025/QH15"
      ],
      "legal_capacity": "VERIFY_HOSTING_VS_LEGAL_ENTITY",
      "foreign_investment_review": "NOT_APPLICABLE",
      "legal_compliance": "PENDING"
    },
    "equity": { "instrument": null, "ownership_percentage": null, "voting_percentage": null, "economic_interest": null },
    "transaction": { "type": null, "agreement_status": "UNKNOWN", "payment_status": "UNKNOWN", "issuance_status": "UNKNOWN" },
    "ownership": { "direct": false, "indirect": false, "chain": [], "ubo": "UNVERIFIED" },
    "evidence": { "level": "E0", "documents": [], "independent_verification": false },
    "current_status": { "state": "V0", "effective_date": null, "last_verified": "2026-12-04" },
    "anomalies": [],
    "conclusion": "INCONCLUSIVE"
  },
  {
    "project": "THH-EVM-001",
    "version": "2.0.0",
    "record_id": "EVM-04-02",
    "verification_type": "PROGRAM_HOSTING_OR_EQUITY",
    "relationship": {
      "source_entity": "ENT-04 (VSAIQC)",
      "target_entity": "ENT-02 (ICISE)"
    },
    "legal_framework": {
      "jurisdiction": ["VN"],
      "entity_type": "UNVERIFIED_ENTITY_TO_SCIENCE_ORG",
      "applicable_laws": [
        "VN Civil Code 91/2015/QH13 (Art. 74)"
      ],
      "legal_capacity": "HIGH_RISK_NON_LEGAL_ENTITY",
      "foreign_investment_review": "NOT_APPLICABLE",
      "legal_compliance": "PENDING"
    },
    "equity": { "instrument": null, "ownership_percentage": null, "voting_percentage": null, "economic_interest": null },
    "transaction": { "type": null, "agreement_status": "UNKNOWN", "payment_status": "UNKNOWN", "issuance_status": "UNKNOWN" },
    "ownership": { "direct": false, "indirect": false, "chain": [], "ubo": "UNVERIFIED" },
    "evidence": { "level": "E0", "documents": [], "independent_verification": false },
    "current_status": { "state": "V0", "effective_date": null, "last_verified": "2026-12-04" },
    "anomalies": [],
    "conclusion": "INCONCLUSIVE"
  },
  {
    "project": "THH-EVM-001",
    "version": "2.0.0",
    "record_id": "EVM-02-05",
    "verification_type": "DIRECT_OR_INDIRECT_EQUITY",
    "relationship": {
      "source_entity": "ENT-02 (ICISE)",
      "target_entity": "ENT-05 (UTH)"
    },
    "legal_framework": {
      "jurisdiction": ["VN"],
      "entity_type": "SCIENCE_ORG_TO_PUBLIC_UNIVERSITY",
      "applicable_laws": [
        "VN Higher Education Law",
        "VN Science, Technology & Innovation Law 93/2025/QH15"
      ],
      "legal_capacity": "CHECK_SPINOFF_OR_JOINT_ENTERPRISE",
      "foreign_investment_review": "NOT_APPLICABLE",
      "legal_compliance": "PENDING"
    },
    "equity": { "instrument": null, "ownership_percentage": null, "voting_percentage": null, "economic_interest": null },
    "transaction": { "type": null, "agreement_status": "UNKNOWN", "payment_status": "UNKNOWN", "issuance_status": "UNKNOWN" },
    "ownership": { "direct": false, "indirect": false, "chain": [], "ubo": "UNVERIFIED" },
    "evidence": { "level": "E0", "documents": [], "independent_verification": false },
    "current_status": { "state": "V0", "effective_date": null, "last_verified": "2026-12-04" },
    "anomalies": [],
    "conclusion": "INCONCLUSIVE"
  },
  {
    "project": "THH-EVM-001",
    "version": "2.0.0",
    "record_id": "EVM-05-02",
    "verification_type": "DIRECT_OR_INDIRECT_EQUITY",
    "relationship": {
      "source_entity": "ENT-05 (UTH)",
      "target_entity": "ENT-02 (ICISE)"
    },
    "legal_framework": {
      "jurisdiction": ["VN"],
      "entity_type": "PUBLIC_UNIVERSITY_TO_SCIENCE_ORG",
      "applicable_laws": [
        "VN Science, Technology & Innovation Law 93/2025/QH15 (Art. 45)",
        "VN Civil Code 91/2015/QH13 (Art. 75-76)"
      ],
      "legal_capacity": "CHECK_CAPITAL_CONTRIBUTION_AUTHORITY",
      "foreign_investment_review": "NOT_APPLICABLE",
      "legal_compliance": "PENDING"
    },
    "equity": { "instrument": null, "ownership_percentage": null, "voting_percentage": null, "economic_interest": null },
    "transaction": { "type": null, "agreement_status": "UNKNOWN", "payment_status": "UNKNOWN", "issuance_status": "UNKNOWN" },
    "ownership": { "direct": false, "indirect": false, "chain": [], "ubo": "UNVERIFIED" },
    "evidence": { "level": "E0", "documents": [], "independent_verification": false },
    "current_status": { "state": "V0", "effective_date": null, "last_verified": "2026-12-04" },
    "anomalies": [],
    "conclusion": "INCONCLUSIVE"
  },
  {
    "project": "THH-EVM-001",
    "version": "2.0.0",
    "record_id": "EVM-03-04",
    "verification_type": "PROGRAM_HOSTING_OR_EQUITY",
    "relationship": {
      "source_entity": "ENT-03 (IFIRSE)",
      "target_entity": "ENT-04 (VSAIQC)"
    },
    "legal_framework": {
      "jurisdiction": ["VN"],
      "entity_type": "SCIENCE_ORG_TO_UNVERIFIED_ENTITY",
      "applicable_laws": [
        "VN Science, Technology & Innovation Law 93/2025/QH15",
        "VN Civil Code 91/2015/QH13 (Art. 74)"
      ],
      "legal_capacity": "VERIFY_ACADEMIC_PROGRAM_VS_SPINOFF",
      "foreign_investment_review": "NOT_APPLICABLE",
      "legal_compliance": "PENDING"
    },
    "equity": { "instrument": null, "ownership_percentage": null, "voting_percentage": null, "economic_interest": null },
    "transaction": { "type": null, "agreement_status": "UNKNOWN", "payment_status": "UNKNOWN", "issuance_status": "UNKNOWN" },
    "ownership": { "direct": false, "indirect": false, "chain": [], "ubo": "UNVERIFIED" },
    "evidence": { "level": "E0", "documents": [], "independent_verification": false },
    "current_status": { "state": "V0", "effective_date": null, "last_verified": "2026-12-04" },
    "anomalies": [],
    "conclusion": "INCONCLUSIVE"
  },
  {
    "project": "THH-EVM-001",
    "version": "2.0.0",
    "record_id": "EVM-04-03",
    "verification_type": "PROGRAM_HOSTING_OR_EQUITY",
    "relationship": {
      "source_entity": "ENT-04 (VSAIQC)",
      "target_entity": "ENT-03 (IFIRSE)"
    },
    "legal_framework": {
      "jurisdiction": ["VN"],
      "entity_type": "UNVERIFIED_ENTITY_TO_SCIENCE_ORG",
      "applicable_laws": [
        "VN Civil Code 91/2015/QH13 (Art. 74)"
      ],
      "legal_capacity": "HIGH_RISK_NON_LEGAL_ENTITY",
      "foreign_investment_review": "NOT_APPLICABLE",
      "legal_compliance": "PENDING"
    },
    "equity": { "instrument": null, "ownership_percentage": null, "voting_percentage": null, "economic_interest": null },
    "transaction": { "type": null, "agreement_status": "UNKNOWN", "payment_status": "UNKNOWN", "issuance_status": "UNKNOWN" },
    "ownership": { "direct": false, "indirect": false, "chain": [], "ubo": "UNVERIFIED" },
    "evidence": { "level": "E0", "documents": [], "independent_verification": false },
    "current_status": { "state": "V0", "effective_date": null, "last_verified": "2026-12-04" },
    "anomalies": [],
    "conclusion": "INCONCLUSIVE"
  },
  {
    "project": "THH-EVM-001",
    "version": "2.0.0",
    "record_id": "EVM-03-05",
    "verification_type": "DIRECT_OR_INDIRECT_EQUITY",
    "relationship": {
      "source_entity": "ENT-03 (IFIRSE)",
      "target_entity": "ENT-05 (UTH)"
    },
    "legal_framework": {
      "jurisdiction": ["VN"],
      "entity_type": "SCIENCE_ORG_TO_PUBLIC_UNIVERSITY",
      "applicable_laws": [
        "VN Science, Technology & Innovation Law 93/2025/QH15 (Art. 45)",
        "VN Higher Education Law"
      ],
      "legal_capacity": "CHECK_IP_COMMERCIALIZATION_ENTERPRISE",
      "foreign_investment_review": "NOT_APPLICABLE",
      "legal_compliance": "PENDING"
    },
    "equity": { "instrument": null, "ownership_percentage": null, "voting_percentage": null, "economic_interest": null },
    "transaction": { "type": null, "agreement_status": "UNKNOWN", "payment_status": "UNKNOWN", "issuance_status": "UNKNOWN" },
    "ownership": { "direct": false, "indirect": false, "chain": [], "ubo": "UNVERIFIED" },
    "evidence": { "level": "E0", "documents": [], "independent_verification": false },
    "current_status": { "state": "V0", "effective_date": null, "last_verified": "2026-12-04" },
    "anomalies": [],
    "conclusion": "INCONCLUSIVE"
  },
  {
    "project": "THH-EVM-001",
    "version": "2.0.0",
    "record_id": "EVM-05-03",
    "verification_type": "DIRECT_OR_INDIRECT_EQUITY",
    "relationship": {
      "source_entity": "ENT-05 (UTH)",
      "target_entity": "ENT-03 (IFIRSE)"
    },
    "legal_framework": {
      "jurisdiction": ["VN"],
      "entity_type": "PUBLIC_UNIVERSITY_TO_SCIENCE_ORG",
      "applicable_laws": [
        "VN Science, Technology & Innovation Law 93/2025/QH15 (Art. 45)",
        "Decree 262/2025/ND-CP"
      ],
      "legal_capacity": "CHECK_CAPITAL_CONTRIBUTION_AUTHORITY",
      "foreign_investment_review": "NOT_APPLICABLE",
      "legal_compliance": "PENDING"
    },
    "equity": { "instrument": null, "ownership_percentage": null, "voting_percentage": null, "economic_interest": null },
    "transaction": { "type": null, "agreement_status": "UNKNOWN", "payment_status": "UNKNOWN", "issuance_status": "UNKNOWN" },
    "ownership": { "direct": false, "indirect": false, "chain": [], "ubo": "UNVERIFIED" },
    "evidence": { "level": "E0", "documents": [], "independent_verification": false },
    "current_status": { "state": "V0", "effective_date": null, "last_verified": "2026-12-04" },
    "anomalies": [],
    "conclusion": "INCONCLUSIVE"
  },
  {
    "project": "THH-EVM-001",
    "version": "2.0.0",
    "record_id": "EVM-04-05",
    "verification_type": "PROGRAM_HOSTING_OR_EQUITY",
    "relationship": {
      "source_entity": "ENT-04 (VSAIQC)",
      "target_entity": "ENT-05 (UTH)"
    },
    "legal_framework": {
      "jurisdiction": ["VN"],
      "entity_type": "UNVERIFIED_ENTITY_TO_PUBLIC_UNIVERSITY",
      "applicable_laws": [
        "VN Civil Code 91/2015/QH13 (Art. 74)",
        "VN Higher Education Law"
      ],
      "legal_capacity": "HIGH_RISK_NON_LEGAL_ENTITY",
      "foreign_investment_review": "NOT_APPLICABLE",
      "legal_compliance": "PENDING"
    },
    "equity": { "instrument": null, "ownership_percentage": null, "voting_percentage": null, "economic_interest": null },
    "transaction": { "type": null, "agreement_status": "UNKNOWN", "payment_status": "UNKNOWN", "issuance_status": "UNKNOWN" },
    "ownership": { "direct": false, "indirect": false, "chain": [], "ubo": "UNVERIFIED" },
    "evidence": { "level": "E0", "documents": [], "independent_verification": false },
    "current_status": { "state": "V0", "effective_date": null, "last_verified": "2026-12-04" },
    "anomalies": [],
    "conclusion": "INCONCLUSIVE"
  },
  {
    "project": "THH-EVM-001",
    "version": "2.0.0",
    "record_id": "EVM-05-04",
    "verification_type": "PROGRAM_HOSTING_OR_EQUITY",
    "relationship": {
      "source_entity": "ENT-05 (UTH)",
      "target_entity": "ENT-04 (VSAIQC)"
    },
    "legal_framework": {
      "jurisdiction": ["VN"],
      "entity_type": "PUBLIC_UNIVERSITY_TO_UNVERIFIED_ENTITY",
      "applicable_laws": [
        "VN Higher Education Law",
        "VN Science, Technology & Innovation Law 93/2025/QH15 (Art. 45)"
      ],
      "legal_capacity": "VERIFY_ACADEMIC_PARTNERSHIP_VS_SPINOFF",
      "foreign_investment_review": "NOT_APPLICABLE",
      "legal_compliance": "PENDING"
    },
    "equity": { "instrument": null, "ownership_percentage": null, "voting_percentage": null, "economic_interest": null },
    "transaction": { "type": null, "agreement_status": "UNKNOWN", "payment_status": "UNKNOWN", "issuance_status": "UNKNOWN" },
    "ownership": { "direct": false, "indirect": false, "chain": [], "ubo": "UNVERIFIED" },
    "evidence": { "level": "E0", "documents": [], "independent_verification": false },
    "current_status": { "state": "V0", "effective_date": null, "last_verified": "2026-12-04" },
    "anomalies": [],
    "conclusion": "INCONCLUSIVE"
  }
]
```