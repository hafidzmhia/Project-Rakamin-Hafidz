#Query For Analytical Performance of Kimia Farma Company from 2020 - 2023

      
    WITH data_analisa AS (
    SELECT
        ft.transaction_id,
        ft.date,
        ft.branch_id,
        kc.branch_name,
        kc.kota,
        kc.provinsi,
        kc.rating AS rating_cabang,
        ft.customer_name,
        p.product_id,
        p.product_name,
        p.price AS actual_price,
        ft.discount_percentage,
        ft.rating AS rating_transaksi,
        CASE
            WHEN p.price <= 50000 THEN 0.10
            WHEN p.price <= 100000 THEN 0.15
            WHEN p.price <= 300000 THEN 0.20
            WHEN p.price <= 500000 THEN 0.25
            ELSE 0.30
        END AS persentase_gross_laba,
        
        p.price * (1 - ft.discount_percentage / 100.0) AS nett_sales,
        (p.price * (1 - ft.discount_percentage / 100.0)) *
        CASE
            WHEN p.price <= 50000 THEN 0.10
            WHEN p.price <= 100000 THEN 0.15
            WHEN p.price <= 300000 THEN 0.20
            WHEN p.price <= 500000 THEN 0.25
            ELSE 0.30
        END AS nett_profit

    FROM `Kimia_Farma.KF_Final_Transaction` ft
    JOIN `Kimia_Farma.KF Kantor Cabang` kc
        ON ft.branch_id = kc.branch_id
    JOIN `Kimia_Farma.KF Product` p
        ON ft.product_id = p.product_id)
        SELECT * FROM data_analisa;
