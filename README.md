export default {
  async fetch(request, env, ctx) {
    return new Response("مرحباً! مشروعك يعمل بنجاح على Cloudflare عبر GitLab! 🚀", {
      headers: { "content-type": "text/plain; charset=utf-8" },
    });
  },
};
