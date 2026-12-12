# 🏭 Warehouse Digital Twin — Smart 3D Warehouse Simulation Platform

Hệ thống Digital Twin 3D mô phỏng và quản lý vận hành kho hàng thông minh công nghiệp thời gian thực. Dự án được kiến trúc tách biệt thành **Frontend (Next.js 16 + React Three Fiber)** và **Backend (ASP.NET Core 10 Web API Clean Architecture)**.

---

## 🏗️ Cấu trúc Repo (Monorepo Architecture)

```text
warehouse_digital_twin/
├── frontend/                     # Ứng dụng mô phỏng 3D Digital Twin (Next.js + Three.js)
│   ├── src/
│   │   ├── app/                  # Next.js App Router (Layouts, Pages, API Routes)
│   │   ├── modules/              # Kiến trúc module hóa (3D Runtime, Store, Sync, Picking...)
│   │   ├── domain/               # Domain entities, schemas, geometry contracts
│   │   └── types.ts              # Global type definitions
│   ├── public/                   # 3D Assets (GLTF/GLB), textures, datasets kho hàng
│   ├── config/                   # Cấu hình warehouse topology & physical defaults
│   ├── tests/                    # E2E & unit test suites (Node test runner)
│   └── package.json
│
├── backend/                      # Dịch vụ Backend Web API chuẩn Clean Architecture (.NET 10)
│   ├── src/
│   │   ├── Warehouse.Core/       # Domain Entities, DTOs, Enums, Interfaces, Business Rules
│   │   ├── Warehouse.Infrastructure/ # EF Core DbContext, Repositories, Caching, Ingest/Seeder
│   │   ├── Warehouse.Api/        # RESTful API Controllers, Swagger/Scalar, Middlewares
│   │   └── Warehouse.Seeder/     # CLI Tool kiểm định topology & nạp dữ liệu mẫu
│   ├── tests/
│   │   ├── Warehouse.Core.Tests/ # Unit tests cho Domain & Service
│   │   └── Warehouse.Api.IntegrationTests/ # Integration tests API endpoints
│   └── WarehouseDataApi.sln
│
├── .gitignore
└── README.md
```

---

## 🚀 Hướng Dẫn Cài Đặt & Khởi Chạy

### 1. Yêu Cầu Môi Trường
- **Node.js**: `v20.x` hoặc `v22.x` trở lên (`npm` đi kèm)
- **.NET SDK**: `.NET 10.0` (hoặc `.NET 9/8`)

---

### 2. Khởi Chạy Backend (ASP.NET Core Web API)

```bash
# Di chuyển vào thư mục backend
cd backend

# Restore dependencies và build solution
dotnet restore
dotnet build

# Chạy Web API
dotnet run --project src/Warehouse.Api
```

- **Swagger UI**: `http://localhost:5000/swagger` (hoặc cổng HTTPS tương ứng)
- **Scalar API Documentation**: `http://localhost:5000/scalar/v1`
- **Health Check**: `http://localhost:5000/health`

#### Tính năng chính của Backend:
- **Chuẩn Clean Architecture** phân tách 4 project: Core, Infrastructure, Api, Seeder.
- **Topology Kho**: Quản lý 28 dãy kệ (`RACK-01` -> `RACK-28`), 1.680 ô chứa hàng, 3.360 vị trí pallet.
- **Vận hành Kho (Inbound / Outbound & Điều phối)**: Quản lý bãi dỡ Container, luồng kiểm tra chất lượng QC, băng chuyền đưa hàng vào kệ (Conveyor putaway), đội xe tự hành AMR và trạm lấy hàng Hatch Picking Station TP6/TP8.
- **Keyset Cursor Pagination & Reseed Generator**: Hỗ trợ phân trang hiệu năng cao và đổi kịch bản kho động.

---

### 3. Khởi Chạy Frontend (3D Digital Twin)

```bash
# Di chuyển vào thư mục frontend
cd frontend

# Cài đặt dependencies
npm install

# Khởi chạy Next.js development server
npm run dev
```

Mở trình duyệt tại: `http://localhost:3000`

#### Tính năng chính của Frontend:
- **3D Engine**: Three.js (`0.186.x`), React Three Fiber (`@react-three/fiber`), `@react-three/drei`.
- **GPU Instancing First**: Sử dụng `InstancedMesh` cho hàng ngàn pallet và khung kệ, giữ draw call thấp (< 60 draw calls).
- **Mô phỏng Vận hành Kho**:
  - Khu vực dỡ Container (Container Unloading Yard) & phiếu nhập hàng Receiving Manifest (ASN).
  - Phân loại pallet ẩm mốc vào phòng sấy (Dry Room), pallet đạt chuẩn lên băng chuyền (Conveyor) đưa vào kệ.
  - Điều phối đội xe tự hành AMR lấy hàng từ kệ chuyển đến trạm Hatch Picking TP6, bãi tập kết thùng rỗng TP8 và khu vực xếp pallet (Stacking Zone).
  - Tải file Excel cấu hình tầng kệ và floor elevation trực tiếp từ UI.
- **Tương tác Raycasting**: Tích hợp `three-mesh-bvh` cho phép hover, click kiểm tra chi tiết thông tin ô kệ, pallet, mã SKU, trạng thái tồn kho tức thì.

---

## 🔒 Kiểm Thử & Kiểm Định (Automated Verification)

### Kiểm thử Backend:
```bash
cd backend
dotnet test
```

### Kiểm thử Frontend:
```bash
cd frontend
npm run lint
npm run test:tlip-selective
npm run test:gtb-performance
```

---

## 👥 Nhóm Tác Giả & Bản Quyền
Dự án được xây dựng cho hệ thống mô phỏng kho thông minh Digital Twin 3D.
Tách biệt độc lập: Frontend (Next.js) & Backend (ASP.NET Core Web API).
