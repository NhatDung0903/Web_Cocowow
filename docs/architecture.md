Chào team,

Đây là tài liệu `architecture.md` mô tả kiến trúc kỹ thuật mà tôi đề xuất cho website Cocowow, dựa trên yêu cầu "đơn giản nhưng hiện đại" và sử dụng ReactJS.

Tài liệu này dành cho CTO (Nam) và Web Developer (Dũng) tham khảo và triển khai.

-----

````markdown
# Kiến trúc Hệ thống (Architecture.md) - Dự án Cocowow

**Phiên bản:** 1.0
**Người tạo:** [Product Owner]
**Ngày:** 23/10/2025

## 1. Tổng quan

Dự án này nhằm xây dựng một website **Giới thiệu Sản phẩm (Showcase)** cho Cocowow. Yêu cầu cốt lõi là website phải "đơn giản" (dễ quản trị, bảo trì) và "hiện đại" (dùng ReactJS, tốc độ nhanh, trải nghiệm mượt mà).

Để đáp ứng các yêu cầu này, chúng ta sẽ KHÔNG sử dụng mô hình SPA (Single Page Application) React thuần. Thay vào đó, chúng ta sẽ triển khai kiến trúc **Jamstack (SSG - Static Site Generation)**.

Kiến trúc này tách biệt hoàn toàn Giao diện (Frontend) khỏi Nội dung (Content), cho phép website được render tĩnh (pre-rendered) thành các file HTML, mang lại hiệu suất và khả năng SEO vượt trội.

## 2. Mục tiêu Kiến trúc

1.  **Hiện đại (Modern):** Sử dụng ReactJS (theo yêu cầu) thông qua framework Next.js.
2.  **Siêu tốc độ (Fast):** Tải trang gần như tức thì (< 1 giây) bằng cách cung cấp các file HTML tĩnh được cache trên CDN.
3.  **SEO Tối ưu (SEO-Friendly):** Các công cụ tìm kiếm (Google) có thể đọc 100% nội dung trang vì nó là HTML thuần, không cần chạy JavaScript để render.
4.  **Bảo mật cao (Secure):** Giảm thiểu bề mặt tấn công do không có cơ sở dữ liệu (database) hay backend phức tạp ở phía máy chủ.
5.  **Dễ dàng cập nhật nội dung (Marketing-Friendly):** Team Marketing (Tùng) có thể tự cập nhật nội dung (sản phẩm, điểm bán) mà không cần can thiệp vào code.
6.  **Đơn giản (Simple):** Đơn giản trong vận hành và triển khai (CI/CD), không cần quản lý máy chủ (Serverless).

## 3. Sơ đồ Kiến trúc Tổng quan

```mermaid
graph TD
    subgraph Team (Quản lý nội dung)
        A[Team Marketing] -- "Cập nhật sản phẩm, điểm bán" --> B[Headless CMS (Vd: Contentful, Sanity)]
    end

    subgraph Development (Xây dựng & Triển khai - CI/CD)
        C[Developer - Dũng] -- "Đẩy code React" --> D[Git Repository (Vd: GitHub)]
        B -- "API cung cấp nội dung" --> E[Next.js (SSG)]
        D -- "Trigger tự động (CI/CD)" --> F[Hosting Platform (Vd: Vercel, Netlify)]
        E -- "Build Time (Xây dựng)" --> F
    end

    subgraph User (Người dùng cuối)
        F -- "Phân phối qua CDN toàn cầu" --> G[Website Tĩnh (HTML, CSS, JS siêu nhanh)]
        G -- "Người dùng xem web" --> H[Trình duyệt của khách]
        H -- "Gửi Form Liên Hệ (B2B)" --> I[Dịch vụ Form (Vd: Formspree)]
        I -- "Gửi email thông báo" --> J[Email của Team Cocowow]
    end
````

## 4\. Các Thành phần Công nghệ (Technology Stack)

### 4.1. Frontend Framework: Next.js (Chế độ SSG)

  * **Công nghệ:** **Next.js** (một framework xây dựng trên ReactJS).
  * **Lý do:** Next.js cho phép chúng ta sử dụng ReactJS nhưng ở chế độ **Static Site Generation (SSG)**.
  * **Cách hoạt động:** Tại "thời điểm build" (Build Time), Next.js sẽ gọi API từ Headless CMS, lấy toàn bộ nội dung, và render trước tất cả các trang (Trang chủ, Giới thiệu, Sản phẩm) ra thành các file `index.html` tĩnh.
  * **Trách nhiệm:** Dũng (Developer) sẽ code toàn bộ giao diện, component bằng React/Next.js.

### 4.2. Quản lý Nội dung (CMS): Headless CMS

  * **Công nghệ (Gợi ý):** **Contentful**, **Sanity**, **Strapi** (tự host).
  * **Lý do:** Đây là hệ thống quản trị nội dung "không đầu", chỉ cung cấp nội dung qua API. Nó tách biệt hoàn toàn nơi quản lý nội dung (cho Tùng) và nơi hiển thị nội dung (cho Dũng).
  * **Trách nhiệm:**
      * Nam/Dũng: Cấu hình các "model" nội dung (Vd: Model "Sản phẩm" có các trường: Tên, Mô tả, Hình ảnh. Model "Điểm bán" có các trường: Tên cửa hàng, Địa chỉ).
      * Tùng: Đăng nhập vào giao diện CMS này để thêm/sửa/xóa sản phẩm, điểm bán.

### 4.3. Hosting & Triển khai (Deployment): Vercel / Netlify

  * **Công nghệ (Gợi ý):** **Vercel** (khuyến nghị vì là "cha đẻ" của Next.js) hoặc **Netlify**.
  * **Lý do:** Đây là các nền tảng hosting được thiết kế chuyên cho Jamstack. Chúng tích hợp hoàn hảo với Git (GitHub) để cung cấp **CI/CD (Continuous Integration/Continuous Deployment)** tự động.
  * **Cách hoạt động:** Chỉ cần kết nối tài khoản GitHub với Vercel. Mỗi khi Dũng `git push` code mới lên, Vercel sẽ tự động:
    1.  Kéo code về.
    2.  Chạy `next build` (quá trình SSG).
    3.  Lấy nội dung mới nhất từ Headless CMS.
    4.  Xuất ra các file HTML tĩnh.
    5.  Deploy các file này lên CDN toàn cầu của họ.

### 4.4. Xử lý Form (Form Handling): Dịch vụ của bên thứ ba

  * **Công nghệ (Gợi ý):** **Netlify Forms**, **Formspree**, **Getform**.
  * **Lý do:** Vì website là tĩnh (không có backend), chúng ta cần một dịch vụ để xử lý việc người dùng gửi "Form Liên Hệ" (cho đối tác B2B).
  * **Cách hoạt động:** Dũng chỉ cần trỏ `action` của thẻ `<form>` trong React đến URL của dịch vụ này. Khi người dùng nhấn gửi, dịch vụ sẽ nhận dữ liệu và tự động gửi email thông báo đến cho team Cocowow.

## 5\. Luồng Công Việc (Workflows)

### 5.1. Luồng Cập nhật Nội dung (Cho team Marketing)

1.  **Tùng** muốn thêm một điểm bán mới.
2.  Tùng đăng nhập vào Headless CMS (Vd: Contentful).
3.  Tùng vào mục "Điểm Bán" và thêm một bản ghi mới (Tên: "Siêu thị ABC", Địa chỉ: "XYZ...").
4.  Tùng nhấn "Publish".
5.  Headless CMS gửi một tín hiệu (webhook) đến Vercel.
6.  Vercel nhận tín hiệu và tự động chạy lại quy trình "Build" (Mục 4.3).
7.  Trong vòng 1-2 phút, website được cập nhật với điểm bán mới mà Dũng không cần can thiệp.

### 5.2. Luồng Triển khai Code (Cho team Kỹ thuật)

1.  **Dũng** muốn thay đổi màu sắc của nút bấm.
2.  Dũng sửa code React/CSS trên máy local.
3.  Dũng chạy lệnh `git push` lên GitHub.
4.  Vercel tự động phát hiện code mới.
5.  Vercel chạy lại quy trình "Build" (Mục 4.3).
6.  Trong vòng 1-2 phút, website được cập nhật với giao diện mới.

## 6\. Kết luận

Kiến trúc Jamstack (Next.js SSG + Headless CMS + Vercel) là lựa chọn tối ưu, cân bằng giữa yêu cầu "hiện đại" (ReactJS) và "đơn giản" (vận hành, bảo trì), đồng thời giải quyết triệt để các bài toán về Tốc độ và SEO cho website giới thiệu sản phẩm.

```
```