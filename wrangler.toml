export default {
  async fetch(request) {
    if (request.method === "OPTIONS") {
      return new Response(null, {
        status: 204,
        headers: {
          "Access-Control-Allow-Origin": "*",
          "Access-Control-Allow-Methods": "GET, POST, PUT, PATCH, DELETE, OPTIONS",
          "Access-Control-Allow-Headers": "*",
        },
      });
    }

    const targetHost = "buygdjesrvrvziarkghq.supabase.co";
    const incomingUrl = new URL(request.url);
    const targetUrl = new URL(incomingUrl.pathname + incomingUrl.search, "https://" + targetHost);

    const headers = new Headers(request.headers);
    headers.set("Host", targetHost);

    const hasBody = request.method !== "GET" && request.method !== "HEAD";
    const proxiedRequest = new Request(targetUrl.toString(), {
      method: request.method,
      headers,
      body: hasBody ? request.body : null,
      redirect: "follow",
    });

    const response = await fetch(proxiedRequest);
    const responseHeaders = new Headers(response.headers);
    responseHeaders.set("Access-Control-Allow-Origin", "*");

    return new Response(response.body, {
      status: response.status,
      statusText: response.statusText,
      headers: responseHeaders,
    });
  },
};
