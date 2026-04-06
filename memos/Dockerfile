ARG BUILD_FROM
FROM neosmemo/memos:stable

# Copy startup script
COPY run.sh /run.sh
RUN chmod +x /run.sh

# Expose port
EXPOSE 5230

CMD ["/run.sh"]
