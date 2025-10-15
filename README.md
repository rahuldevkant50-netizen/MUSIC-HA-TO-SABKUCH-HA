<?php
// index.php - Lists tracks (reads from SQLite DB)
$dbFile = __DIR__ . '/tracks.db';
if (!file_exists($dbFile)) {
    // If DB doesn't exist yet, create it (upload.php will also ensure creation)
    $db = new SQLite3($dbFile);
    $db->exec("CREATE TABLE IF NOT EXISTS tracks (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        title TEXT,
        artist TEXT,
        filename TEXT,
        original_name TEXT,
        uploaded_at DATETIME DEFAULT CURRENT_TIMESTAMP
    )");
    $db->close();
}

$db = new SQLite3($dbFile);
$results = $db->query('SELECT * FROM tracks ORDER BY uploaded_at DESC');
$tracks = [];
while ($row = $results->fetchArray(SQLITE3_ASSOC)) $tracks[] = $row;
$db->close();
?>
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <title>Music Is My Wolrd - Library</title>
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <!-- Google AdSense placeholder -->
  <!-- <script data-ad-client="ca-pub-XXXXXXXXXXXX" async src="https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js"></script> -->
  <style>
    body{font-family:Arial,Helvetica,sans-serif;max-width:960px;margin:18px auto;padding:12px}
    header{display:flex;justify-content:space-between;align-items:center}
    .track{border-bottom:1px solid #e6e6e6;padding:10px 0;display:flex;justify-content:space-between;align-items:center}
    .meta{flex:1}
    .actions{white-space:nowrap;margin-left:12px}
    .ad{margin:12px 0;text-align:center;border:1px dashed #ccc;padding:12px}
    a.button{background:#1f8ef1;color:#fff;padding:8px 12px;border-radius:6px;text-decoration:none}
  </style>
</head>
<body>
  <header>
    <h1>Music Is My Wolrd - Library</h1>
    <nav><a class="button" href="upload.html">Upload</a></nav>
  </header>

  <div class="ad">
    <!-- Put your AdSense code here -->
    AD PLACEHOLDER (insert AdSense code into index.php)
  </div>

  <?php if (count($tracks) === 0): ?>
    <p>No tracks yet. <a href="upload.html">Upload one</a>.</p>
  <?php endif; ?>

  <?php foreach($tracks as $t): ?>
    <div class="track">
      <div class="meta">
        <strong><?= htmlspecialchars($t['title']) ?></strong> — <em><?= htmlspecialchars($t['artist']) ?></em><br>
        <small>Uploaded: <?= htmlspecialchars($t['uploaded_at']) ?></small>
      </div>
      <div class="actions">
        <a href="play.php?id=<?= $t['id'] ?>">Play</a> |
        <a href="download.php?id=<?= $t['id'] ?>">Download</a> |
        <form style="display:inline" method="post" action="delete.php" onsubmit="return confirm('Delete this track?');">
          <input type="hidden" name="id" value="<?= $t['id'] ?>">
          <button style="background:none;border:none;color:#d33;cursor:pointer;padding:0">Delete</button>
        </form>
      </div>
    </div>
  <?php endforeach; ?>

</body>
</html>
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <title>Upload Track - Music Is My Wolrd</title>
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <style>body{font-family:Arial,Helvetica,sans-serif;max-width:700px;margin:20px auto;padding:12px} label{display:block;margin-bottom:8px}</style>
</head>
<body>
  <h1>Upload Track</h1>
  <form action="upload.php" method="post" enctype="multipart/form-data">
    <label>Title<br><input type="text" name="title" style="width:100%" placeholder="Song title (optional)"></label>
    <label>Artist<br><input type="text" name="artist" style="width:100%" placeholder="Artist name (optional)"></label>
    <label>Audio file (MP3/WAV/M4A)<br><input type="file" name="track" accept="audio/*" required></label>
    <p><small>Max file size: 50 MB (server must allow via php.ini upload_max_filesize and post_max_size)</small></p>
    <button type="submit">Upload</button>
  </form>
  <p><a href="index.php">Back to library</a></p>
</body>
</html>
<?php
// upload.php - handles uploads and stores metadata in SQLite
ini_set('display_errors', 1);
$uploadDir = __DIR__ . '/uploads';
if (!is_dir($uploadDir)) mkdir($uploadDir, 0755, true);

// DB
$dbFile = __DIR__ . '/tracks.db';
$db = new SQLite3($dbFile);
$db->exec("CREATE TABLE IF NOT EXISTS tracks (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    title TEXT,
    artist TEXT,
    filename TEXT,
    original_name TEXT,
    uploaded_at DATETIME DEFAULT CURRENT_TIMESTAMP
)");

// Basic checks
if ($_SERVER['REQUEST_METHOD'] !== 'POST') {
    header('Location: upload.html');
    exit;
}
if (!isset($_FILES['track']) || $_FILES['track']['error'] !== UPLOAD_ERR_OK) {
    die('Upload failed. Please try again.');
}

// File validation
$allowedMimes = ['audio/mpeg','audio/mp3','audio/wav','audio/x-wav','audio/x-m4a','audio/mp4','audio/aac','audio/ogg'];
$fileTmp = $_FILES['track']['tmp_name'];
$fileName = $_FILES['track']['name'];
$fileSize = $_FILES['track']['size'];
$fileType = mime_content_type($fileTmp);

if ($fileSize > 50 * 1024 * 1024) die('File too large (limit 50MB).');

// Simple mime/extension check
$ext = strtolower(pathinfo($fileName, PATHINFO_EXTENSION));
$allowedExts = ['mp3','wav','m4a','aac','ogg','mp4'];
if (!in_array($ext, $allowedExts) && !in_array($fileType, $allowedMimes)) {
    die('Unsupported file type.');
}

// Sanitize and create unique filename
$safeBase = preg_replace('/[^A-Za-z0-9._-]/', '_', pathinfo($fileName, PATHINFO_FILENAME));
$unique = time() . '-' . $safeBase . '.' . $ext;
$dest = $uploadDir . '/' . $unique;

if (!move_uploaded_file($fileTmp, $dest)) die('Failed to move uploaded file.');

// Insert into DB
$title = trim($_POST['title'] ?? '');
$artist = trim($_POST['artist'] ?? '');
if ($title === '') $title = $fileName;
if ($artist === '') $artist = 'Unknown';

$stmt = $db->prepare('INSERT INTO tracks (title, artist, filename, original_name) VALUES (:title, :artist, :filename, :original)');
$stmt->bindValue(':title', $title, SQLITE3_TEXT);
$stmt->bindValue(':artist', $artist, SQLITE3_TEXT);
$stmt->bindValue(':filename', $unique, SQLITE3_TEXT);
$stmt->bindValue(':original', $fileName, SQLITE3_TEXT);
$stmt->execute();

$db->close();
// Redirect back to home
header('Location: index.php');
exit;
?>
<?php
// play.php - simple page to play a track by id
$id = intval($_GET['id'] ?? 0);
if ($id <= 0) { header('Location: index.php'); exit; }

$db = new SQLite3(__DIR__ . '/tracks.db');
$stmt = $db->prepare('SELECT * FROM tracks WHERE id = :id');
$stmt->bindValue(':id', $id, SQLITE3_INTEGER);
$res = $stmt->execute();
$track = $res->fetchArray(SQLITE3_ASSOC);
$db->close();

if (!$track) { http_response_code(404); echo "Track not found."; exit; }
?>
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <title>Play - <?= htmlspecialchars($track['title']) ?></title>
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <style>body{font-family:Arial,Helvetica,sans-serif;max-width:700px;margin:20px auto;padding:12px}</style>
</head>
<body>
  <h1><?= htmlspecialchars($track['title']) ?></h1>
  <p><em><?= htmlspecialchars($track['artist']) ?></em></p>
  <audio controls style="width:100%">
    <source src="uploads/<?= rawurlencode($track['filename']) ?>" type="audio/mpeg">
    Your browser does not support the audio element.
  </audio>
  <p>
    <a href="download.php?id=<?= $track['id'] ?>">Download</a> |
    <a href="index.php">Back</a>
  </p>
</body>
</html>
<?php
// download.php - forces download of the original filename
$id = intval($_GET['id'] ?? 0);
if ($id <= 0) { header('Location: index.php'); exit; }

$db = new SQLite3(__DIR__ . '/tracks.db');
$stmt = $db->prepare('SELECT * FROM tracks WHERE id = :id');
$stmt->bindValue(':id', $id, SQLITE3_INTEGER);
$res = $stmt->execute();
$track = $res->fetchArray(SQLITE3_ASSOC);
$db->close();

if (!$track) { http_response_code(404); echo "Not found"; exit; }

$path = __DIR__ . '/uploads/' . $track['filename'];
if (!file_exists($path)) { http_response_code(404); echo "File missing"; exit; }

$original = $track['original_name'];
// Output headers to force download
header('Content-Description: File Transfer');
header('Content-Type: application/octet-stream');
header('Content-Disposition: attachment; filename="' . basename($original) . '"');
header('Expires: 0');
header('Cache-Control: must-revalidate');
header('Pragma: public');
header('Content-Length: ' . filesize($path));
readfile($path);
exit;
?>
<?php
// delete.php - deletes a track and its file (no auth in this template)
if ($_SERVER['REQUEST_METHOD'] !== 'POST') { header('Location: index.php'); exit; }
$id = intval($_POST['id'] ?? 0);
if ($id <= 0) { header('Location: index.php'); exit; }

$db = new SQLite3(__DIR__ . '/tracks.db');
$stmt = $db->prepare('SELECT filename FROM tracks WHERE id = :id');
$stmt->bindValue(':id', $id, SQLITE3_INTEGER);
$res = $stmt->execute();
$row = $res->fetchArray(SQLITE3_ASSOC);
if ($row) {
    $file = __DIR__ . '/uploads/' . $row['filename'];
    if (file_exists($file)) @unlink($file);
    $del = $db->prepare('DELETE FROM tracks WHERE id = :id');
    $del->bindValue(':id', $id, SQLITE3_INTEGER);
    $del->execute();
}
$db->close();
header('Location: index.php');
exit;
?>
Music Is My Wolrd - Simple PHP + SQLite upload site
---------------------------------------------------

Files:
- index.php
- upload.html
- upload.php
- play.php
- download.php
- delete.php
- uploads/   (directory where audio will be stored)
- tracks.db  (will be created automatically)

Requirements:
- PHP 7.0+ with SQLite3 extension enabled
- A writable uploads/ directory (permissions 0755 or 0775)
- Ensure php.ini allows files up to 50MB:
    upload_max_filesize = 50M
    post_max_size = 60M
- For production, run under HTTPS.

Install:
1. Upload all files to your web server within a folder (e.g., public_html/music).
2. Ensure 'uploads' directory exists and is writable:
   mkdir uploads
   chmod 755 uploads
3. Visit index.php in a browser. Uploads will create the SQLite DB automatically.

AdSense:
- Add your AdSense script into index.php where the AD PLACEHOLDER comment is.
- Make sure you own or have distribution rights for all uploaded music before monetizing.

Important notes:
- This template is intentionally minimal. It does NOT include:
  - Authentication (anyone can upload/delete). Add at least a simple password check.
  - File scanning/virus checking.
  - Rate limits, quotas, or moderation.
- Hosting copyrighted music without appropriate rights can get you penalized or legally pursued.
