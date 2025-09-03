const CACHE_NAME = 'pill-reminder-cache-v1';
const URLS_TO_CACHE = [
  '/',
  '/index.html',
  '/index.css',
  '/index.tsx',
  '/manifest.json',
  'https://fonts.googleapis.com/css2?family=Poppins:wght@400;500;600&display=swap',
  'https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined:opsz,wght,FILL,GRAD@20..48,100..700,0..1,-50..200'
];

self.addEventListener('install', event => {
  event.waitUntil(
    caches.open(CACHE_NAME)
      .then(cache => {
        console.log('Opened cache');
        return cache.addAll(URLS_TO_CACHE);
      })
  );
  self.skipWaiting();
});

self.addEventListener('fetch', event => {
  event.respondWith(
    caches.match(event.request)
      .then(response => {
        return response || fetch(event.request);
      })
  );
});

self.addEventListener('notificationclick', event => {
  const notificationData = event.notification.data;
  event.notification.close();

  event.waitUntil(
    clients.matchAll({ type: 'window', includeUncontrolled: true }).then(clientList => {
      if (clientList.length > 0) {
        const client = clientList[0];
        client.postMessage({ type: 'SHOW_MODAL', notification: notificationData });
        return client.focus();
      }
      if (clients.openWindow) {
        return clients.openWindow('/').then(client => {
            // A small delay to ensure the client is ready to receive the message.
            return new Promise(resolve => setTimeout(resolve, 500)).then(() => {
                 client.postMessage({ type: 'SHOW_MODAL', notification: notificationData });
            });
        });
      }
    })
  );
});

// This listener is a placeholder for true push notifications from a server,
// which are required for alarms to work when the browser is fully closed.
self.addEventListener('push', event => {
    const data = event.data.json();
    self.registration.showNotification(data.title, {
        body: data.body,
        icon: 'icon-192.png'
    });
});