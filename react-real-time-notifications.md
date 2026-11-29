

```jsx
import { useState, useEffect, useMemo, useCallback, useRef } from "react";

const CACHE_DURATION = 60 * 1000;

function Notifications({
  socket,
  getNotifications,
  seenNotifications,
  notificationsStore,
  currentCompany,
  changeCompany,
  statuses,
  navigate,
  locale,
  t,
}) {
  const [isOpen, setIsOpen] = useState(false);
  const [notifications, setNotifications] = useState([]);
  const [selectedStatus, setSelectedStatus] = useState("all");
  const [loading, setLoading] = useState(false);

  const containerRef = useRef(null);

  const filteredNotifications = useMemo(() => {
    if (selectedStatus === "all") {
      return notifications;
    }

    return notifications.filter(
      (item) => item.data?.status === selectedStatus
    );
  }, [notifications, selectedStatus]);

  const fetchNotifications = useCallback(async () => {
    try {
      const response = await getNotifications();
      const data = response.data;

      setNotifications(data);
      notificationsStore.setNotificationsList(data);

      localStorage.setItem(
        "notifications_last_fetched_time",
        Date.now().toString()
      );

      return data;
    } catch (error) {
      console.error("Failed to fetch notifications:", error);
      return null;
    }
  }, [getNotifications, notificationsStore]);

  const isCacheStale = useCallback(() => {
    const lastFetchTime = localStorage.getItem(
      "notifications_last_fetched_time"
    );

    if (!lastFetchTime) return true;

    return Date.now() - Number(lastFetchTime) > CACHE_DURATION;
  }, []);

  useEffect(() => {
    const cachedNotifications = notificationsStore.getNotificationsList();

    if (!cachedNotifications?.length || isCacheStale()) {
      fetchNotifications();
    } else {
      setNotifications(cachedNotifications);
    }
  }, [fetchNotifications, isCacheStale, notificationsStore]);

  const handleToggle = () => {
    setSelectedStatus("all");
    setIsOpen((prev) => !prev);
  };

  const handleClose = useCallback(() => {
    setIsOpen(false);
  }, []);

  useEffect(() => {
    if (!isOpen) return;

    const handleClickOutside = (event) => {
      if (
        containerRef.current &&
        !containerRef.current.contains(event.target)
      ) {
        handleClose();
      }
    };

    document.addEventListener("mousedown", handleClickOutside);

    return () => {
      document.removeEventListener("mousedown", handleClickOutside);
    };
  }, [isOpen, handleClose]);

  const handleSeenAll = async () => {
    setLoading(true);

    try {
      const ids = notifications.map((item) => item.id);

      await seenNotifications(ids);
      await fetchNotifications();
    } catch (error) {
      console.error("Failed to mark notifications as read:", error);
    } finally {
      setLoading(false);
    }
  };

  const handleNotificationClick = async (item) => {
    if (currentCompany?.id !== item.company?.id) {
      await changeCompany(item.company.id);
    }

    navigate(`/dashboard/requests/${item.data.load_notification_id}`);
  };

  const handleSocketMessage = useCallback(async () => {
    const oldIds = new Set(notifications.map((item) => item.id));

    const updatedNotifications = await fetchNotifications();

    if (!updatedNotifications) return;

    const newNotifications = updatedNotifications.filter(
      (item) => !oldIds.has(item.id)
    );

  }, [notifications, fetchNotifications]);

  const handleSocketDelete = useCallback(() => {
    fetchNotifications();
  }, [fetchNotifications]);

  useEffect(() => {
    if (!socket) return;

    socket.on("message", handleSocketMessage);
    socket.on("delete", handleSocketDelete);

    return () => {
      socket.off("message", handleSocketMessage);
      socket.off("delete", handleSocketDelete);
    };
  }, [socket, handleSocketMessage, handleSocketDelete]);

  const getStatusCount = (statusId) => {
    if (statusId === "all") return notifications.length;

    return notifications.filter(
      (item) => item.data?.status === statusId
    ).length;
  };

  return (
    <div
      ref={containerRef}
      className="relative inline-block"
      dir={direction}
    >
      <button
        type="button"
        onClick={handleToggle}
        className="relative cursor-pointer"
        aria-label="Notifications"
        aria-expanded={isOpen}
      >
        <img
          src="/static/icons/notification-icon.png"
          width={35}
          height={35}
          alt="Notifications"
        />

        {notifications.length > 0 && (
          <span className="absolute bottom-6 right-6 min-h-3 min-w-3 rounded-full bg-primary" />
        )}
      </button>

      {isOpen && (
        <div
          className="absolute -right-20 lg:right-0 z-10 mt-2
          w-72 lg:w-96 origin-top-right rounded-xl bg-white
          shadow-lg ring-1 ring-black/5"
          role="menu"
        >
          {!notifications.length ? (
            <p className="py-4 text-center text-sm text-gray-500">
              {t("no_notification")}
            </p>
          ) : (
            <>
              <div className="flex items-center justify-between border-b pb-2">
                <p className="px-4 text-sm text-primary">
                  {t("notifications")} ({notifications.length})
                </p>

                <button
                  type="button"
                  disabled={loading}
                  onClick={handleSeenAll}
                  className="px-3 text-xs font-bold"
                >
                  {loading ? "Loading..." : t("read_all")}
                </button>
              </div>

              <div className="my-2 flex max-w-full overflow-x-auto whitespace-nowrap">
                {[{ id: "all", name: "همه" }, ...statuses].map(
                  (status) => (
                    <button
                      key={status.id}
                      type="button"
                      onClick={() => setSelectedStatus(status.id)}
                      className={`mx-1 rounded-lg border p-1 text-xs ${
                        selectedStatus === status.id
                          ? "bg-primary text-white"
                          : "bg-white text-gray-600"
                      }`}
                    >
                      {status.name} ({getStatusCount(status.id)})
                    </button>
                  )
                )}
              </div>

              <div className="max-h-[340px] overflow-y-auto">
                {filteredNotifications.length ? (
                  <ul>
                    {filteredNotifications.map((item) => (
                      <li
                        key={item.id}
                        onClick={() => handleNotificationClick(item)}
                        className="flex cursor-pointer items-center justify-between
                        border-b px-4 py-2 hover:bg-gray-200"
                      >
                        <div className="flex w-[90%] items-start">
                          <span className="ml-2 h-3 w-3 rounded-full bg-yellow-500" />

                          <div className="flex w-full flex-col text-xs text-gray-600">
                            <span className="mb-1 rounded bg-primary px-1 text-white">
                              {item.company?.name}
                            </span>

                            <span>{item.data?.message}</span>

                            <span className="pt-2 text-xs">
                              {item.created_at}
                            </span>
                          </div>
                        </div>
                      </li>
                    ))}
                  </ul>
                ) : (
                  <p className="py-4 text-center text-sm text-gray-500">
                    {t("no_notification")}
                  </p>
                )}
              </div>
            </>
          )}
        </div>
      )}
    </div>
  );
}

export default Notifications;
```

