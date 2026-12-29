SELECT column_name
FROM information_schema.columns
WHERE table_schema = 'public'
 AND table_name = 'pengguna'
 AND column_name IN ('kata_sandi_hash', 'versi_token')
ORDER BY column_name;